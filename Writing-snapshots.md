[中文](https://github.com/incloon/easy_config/wiki/写出快照) · [Pipeline program](https://github.com/incloon/easy_config/blob/main/examples/pipeline.cpp) · [Input file](https://github.com/incloon/easy_config/blob/main/examples/pipeline.cfg)

`ezcfg::serialize(value)` answers **what values are in use?** It does not edit the original document. Keep hand-written configuration separate from generated snapshots.

## Check a round trip by value

```cpp
#include <interpreter.hpp>
#include <serializer.hpp>
#include <iostream>
#include <string>

struct Clip {
    std::string name;
    unsigned frames;
    bool loop = false;
    bool operator==(const Clip&) const = default;
};

int main() {
    ezcfg::Interpreter source(R"({.name = "intro" ".wav", .frames = 48'000 * 2})", false);
    Clip original{};
    source.parse(original);
    if (source) return 1;

    const auto snapshot = ezcfg::serialize(original);
    std::cout << snapshot << '\n';
    ezcfg::Interpreter saved(snapshot, false);
    Clip restored{};
    saved.parse(restored);
    return !saved && restored == original ? 0 : 1;
}
```

```text
{.name = "intro.wav", .frames = 96000u, .loop = false}
```

The two strings became one, the frame count is an unsigned literal, and the default flag is explicit. `operator==` is only needed here to verify equality. `serialize` returns a string; the application decides where to write it.

## A file you can edit

After [building the examples](https://github.com/incloon/easy_config/tree/main/examples), run from the repository root:

```sh
./build/examples-only/examples/pipeline examples/pipeline.cfg > build/snapshot.cfg
./build/examples-only/examples/pipeline build/snapshot.cfg
```

Change the grid calculations in the original file and rerun. The example checks equality of the full nested pipeline, including multiline shader text. Never redirect output onto the input file: the shell can truncate it before the program starts.

## What might change or fail?

- All aggregate members are written in declaration order. Unordered containers use their current iteration order. Equal values need not have byte-identical representations.
- An enum with several names for one value uses the first reflected name. Unnamed enum values and non-finite floats throw `std::domain_error`.
- Unsupported leaves such as `const char*` are rejected at compile time. Store owned text in `std::string` instead.
- A successfully constructed object need not be serializable. If a constructor converts milliseconds into an internal sample count, keep a separate aggregate with the original settings when those are what you need to save.
