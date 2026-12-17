[中文](https://github.com/incloon/easy_config/wiki/安全重载) · [Complete program: reload.cpp](https://github.com/incloon/easy_config/blob/main/examples/reload.cpp)

## Why a failed reload can change a live server

Consider `struct Server { std::string host = "localhost"; unsigned short port = 8080; };`. A server is running at `studio:9000`. Reading `{.host = "unpublished", .port = -1}` directly into it can change `host` **before** the port fails to parse. Catching the exception does not undo the first assignment.

Use a fresh candidate for each replacement. Read it, check the end of input, apply application-specific checks, then move it into place. This protects against a rejected parse; it does not provide synchronization for concurrent access.

```cpp
#include <interpreter.hpp>
#include <iostream>
#include <string>
#include <utility>

struct Server {
    std::string host = "localhost";
    unsigned short port = 8080;
};

bool replace(Server& live, const std::string& text) {
    try {
        ezcfg::Interpreter input(text, false);
        Server next{};
        input.parse(next);
        if (input || next.port == 0) return false;
        live = std::move(next);
        return true;
    } catch (const ezcfg::ParseError& e) {
        std::cerr << e.what() << '\n';
        return false;
    }
}

int main() {
    Server live{"studio", 9000};
    if (replace(live, R"({.host = "unpublished", .port = -1})")) return 1;
    if (replace(live, "{.port = 0}") || replace(live, "{}; {}")) return 1;
    std::cout << live.host << ':' << live.port << '\n';
    if (!replace(live, "{.port = 8000 + 80}")) return 1;
    std::cout << live.host << ':' << live.port << '\n';
}
```

The first rejection prints a narrowing diagnostic to standard error. Standard output shows `studio:9000`, then `localhost:8080`. The last update omits the host and gets the **new** `Server`'s default.

## In-place parsing is different

For an omitted aggregate member, `parse(existing)` keeps its current value if the declaration has a default member initializer. Otherwise it value-initializes the member. Containers are repopulated; omitted fixed-array elements are value-initialized. This is not a general patch operation.

## Reading the right error

- `input` converts to `true` when a token remains, **not** when a parse succeeds. A trailing semicolon is already consumed.
- `loadFile` returns `false` for unreadable files. `loadSource` returns `false` for empty text. A lexical failure during loading throws. Either failure leaves the interpreter empty. Errors encountered later by `parse` are a separate matter.
- `ParseError::file()`, `line()`, `column()` and `message()` provide structured diagnostics. Columns count bytes from 1. Unknown enumerators point at the start of the qualified name. Exceptions from user constructors propagate separately.
- By default a string token is described by its byte length. `input.setDiagnosticStringPreview(true)` exposes an escaped preview of up to 64 input bytes. Keep it disabled for secrets. This is not a general-purpose log scrubber: identifiers, paths and application exceptions may still contain sensitive data.
