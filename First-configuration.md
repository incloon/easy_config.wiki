[中文](https://github.com/incloon/easy_config/wiki/快速上手) · [Run a complete example online](https://godbolt.org/z/vhaMdnPzK)

## From a tempo to a delay

At 120 beats per minute, a beat lasts 500 ms. A half-beat echo should arrive after 250 ms. Put the calculation, not just its result, in `echo.cfg`:

```cpp
{.delay_ms = 60'000 / 120 / 2}
```

Save this program as `echo.cpp` next to the file, in the repository root:

```cpp
#include <interpreter.hpp>
#include <iostream>

struct Echo {
    unsigned delay_ms;
    unsigned repeats = 3;
};

int main() {
    try {
        ezcfg::Interpreter input("echo.cfg");
        Echo echo{};
        input.parse(echo);
        if (input) {
            std::cerr << "Expected exactly one echo\n";
            return 1;
        }
        std::cout << echo.repeats << " repeats, " << echo.delay_ms << " ms apart\n";
    } catch (const ezcfg::ParseError& e) {
        std::cerr << e.what() << '\n';
        return 1;
    }
}
```

Use GCC 16.1 or newer. The headers need C++26 static reflection, not a separately linked library.

```sh
g++ -std=c++26 -freflection -Iinclude echo.cpp -o echo
./echo
```

You should see `3 repeats, 250 ms apart`. Change `120` to `100` in the **file** and rerun: the delay becomes 300 ms without rebuilding. To use a string instead, replace the constructor line with `ezcfg::Interpreter input("{.delay_ms = 250}", false);`. Without `false`, the argument is a file path.

## Add it to an existing CMake project

With the checkout under `third/easy_config` and CMake 3.30+, link the interface target to your executable:

```cmake
add_subdirectory(third/easy_config)
target_link_libraries(my_app PRIVATE ezcfg::ezcfg)
```

The target propagates the include path, C++26 and `-freflection`. The library's tests and examples are not built as a subproject. To try the standalone programs instead, follow the [examples guide](https://github.com/incloon/easy_config/tree/main/examples).

## If something goes wrong

- **Cannot open file:** a relative path is resolved from the process working directory, not the directory containing the source or executable.
- **`<meta>` not found:** check the compiler and matching standard library. Verify that the actual compile command includes `-freflection`.
- **Unexpected trailing input:** `parse` reads a value, not necessarily the entire stream. The `if (input)` check in this example deliberately rejects a second value.

Next: [What can I put in a configuration file?](https://github.com/incloon/easy_config/wiki/Initializer-syntax)
