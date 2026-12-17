[中文](https://github.com/incloon/easy_config/wiki/构造对象) · [Run the immutable tile example](https://github.com/incloon/easy_config/tree/main/examples#3-construct-immutable-tiles--tilescpp)

## Which entry point should I use?

| Situation | Entry point |
| --- | --- |
| Existing writable aggregate or supported container | `input.parse(value)` |
| Non-aggregate with one inferable constructor | `auto value = input.construct<T>()` |
| Overloads, constructor templates or explicit argument count | `auto value = input.constructWith<T, Args...>()` |
| Existing assignable non-aggregate with an inferable constructor | `input.parse(value)` constructs a replacement before assigning it. |

The parser considers accessible, non-deleted constructors other than copy and move constructors. An inferred signature permits trailing default arguments. Designators such as `.width = 32` are for aggregate members, not parameter names.

## Let C++ resolve an overload

The two inputs below are both lists of one value. Specify the type of that value rather than asking the parser to guess which constructor you meant.

```cpp
#include <interpreter.hpp>
#include <iostream>
#include <string>

struct Track {
    const std::string name;
    explicit Track(unsigned n) : name("Track " + std::to_string(n)) {}
    explicit Track(const std::string& s) : name(s) {}
};

int main() {
    ezcfg::Interpreter input(R"({2 + 1}; {"Vocals"})", false);
    const auto numbered = input.constructWith<Track, unsigned>();
    const auto named = input.constructWith<Track, std::string>();
    std::cout << numbered.name << ": " << named.name << '\n';
}
```

Output: `Track 3: Vocals`. `constructWith` tells the parser what to read; the compiler resolves the resulting `T{...}`. For a class taking a `std::initializer_list<int>`, request the elements individually, for example `constructWith<T, int, int>()` for `{1, 2}`.

## Syntax errors and domain errors

[tiles.cpp](https://github.com/incloon/easy_config/blob/main/examples/tiles.cpp) takes one string containing a tile, another tile and a list of tiles. In `{32}; {64, 8}; {{8}, {16, 32}}`, the inferred first tile and the first list element use height 16.

- `{-1}; {64, 8}; {}` fails while converting the first width to unsigned. The parser throws `ezcfg::ParseError`.
- `{3}; {64, 8}; {}` passes numeric checks, but 3 is not a power of two. `Tile` throws `std::invalid_argument` and the exception propagates.

**Own what you keep.** `Track` copies the string into its own storage. Keeping a view of the constructor argument instead would leave a dangling view after the call. The parser rejects known borrowed standard targets, but cannot infer what a custom constructor stores. Constructor arguments also cannot be reconstructed automatically for writing; see [Writing snapshots](https://github.com/incloon/easy_config/wiki/Writing-snapshots).
