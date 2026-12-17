[中文](https://github.com/incloon/easy_config/wiki/初始化语法) · [Edit a pattern online](https://godbolt.org/z/vhaMdnPzK)

`easy_config` reads values. Do not include the variable name, declaration, or assignment before the outer braces. The destination type determines what the text means.

## How the destination changes the grammar

Using the `Hit` declaration in [beat.cpp](https://github.com/incloon/easy_config/blob/main/examples/beat.cpp):

| Destination | Input | Result |
| --- | --- | --- |
| `Hit` | `{240, Drum::hat}` | Positional; velocity defaults to 100 on a new hit. |
| `Hit` | `{.tick{240}, .drum = Drum::hat,}` | Same value, with two forms of member designator and a trailing comma. |
| `std::vector<Hit>` | `{{0, Drum::kick}, {240, Drum::hat}}` | Two independently initialized hits. |
| `std::array<int, 3>` | `{2, 4}` | Last element is zero. |
| `std::map<std::string, int>` | `{{"left", 2}, {"right", 4}}` | Each entry is a key/value pair. |

Designators may skip members, but cannot repeat, go backwards or mix with positional entries at the same level. Keep braces on nested lists. Members must be writable. Aggregates with base classes are not supported.

For a scoped enum, use `Drum::hat`, not `hat` or a numeric cast. A leading `::` requires the full scope. An unscoped enum may also use a bare enumerator or enclosing scope. The parser looks in the destination enum, not through C++ `using` declarations.

## Expressions are evaluated before conversion

```cpp
#include <interpreter.hpp>
#include <iostream>

int main() {
    ezcfg::Interpreter input("5 / 2; 5.0 / 2; (1, 7) + 1", false);
    const double a = input.parseExpression();
    const double b = input.parseExpression();
    const int c = input.parseExpression();
    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

The result is `2 2.5 8`. Assigning the first result to `double` does not undo integer division. `parseExpression()` returns `ArithmeticT`; use `visit` if the evaluated type matters. Separate top-level expressions with `;`. In a list, `1, 7` means two entries, but `(1, 7)` means one entry with value 7.

- Standard decimal, binary, octal and hex integers, digit separators, decimal and hex floats, booleans and ordinary single-byte characters are supported. Operators: unary `+` and `-`, binary `+`, `-`, `*`, `/`, `%`, comma and parentheses.
- Braced initialization checks narrowing. For an 8-bit unsigned destination, `{300}` fails; an **unbraced top-level** `parse` uses ordinary numeric conversion instead. Division by zero, signed overflow and floating arithmetic overflow are errors.
- Strings can be ordinary, raw or adjacent. `"shaders/" "bloom.comp"` is one string. Use `R"glsl(...)glsl"` for embedded source. Native character arrays need space for the null terminator.
- Comments: `//`, `/* ... */`, or `#` outside literals. Identifiers are ASCII. Variables, functions, casts, preprocessor directives and arbitrary C++ statements are not evaluated.

See the [compiler comparison tests](https://github.com/incloon/easy_config/blob/main/tests/numeric_test.cpp) for boundary cases, or [construct an object](https://github.com/incloon/easy_config/wiki/Constructing-objects) when field assignment is not appropriate.
