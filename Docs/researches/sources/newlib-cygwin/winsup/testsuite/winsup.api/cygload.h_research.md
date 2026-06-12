# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/cygload.h

## Purpose
This header declares the C++ infrastructure used by `cygload.cc` to connect a Windows-native process to `cygwin1.dll`.

## Important APIs and Data Structures
- `windows_error` converts `GetLastError()` values into `std::runtime_error` messages.
- `cygwin::padding` reserves and backs up stack space so Cygwin can place thread-local data at the top of the stack safely.
- `cygwin::connector` loads the DLL, resolves Cygwin symbols, exposes errno/string/path helpers, and manages a signal-waiting thread.
- `connector::get_symbol<T>` wraps `GetProcAddress`.
- `cygwin::error` formats Cygwin errno values through a connector.
- Callback storage uses `std::map<int, signal_handler *>`.

## Control Flow
The header itself only defines constructors/destructors and method contracts plus the inline `get_symbol` template. Users are expected to declare `cygwin::padding` at the earliest possible startup point, then construct `cygwin::connector`. `set_handler` registers signal callbacks that are invoked by the connector's background signal thread.

## Dependencies
- `<windows.h>` for `HMODULE`, `HANDLE`, `CRITICAL_SECTION`, `DWORD`, and `GetProcAddress`.
- C++ headers `<functional>`, `<stdexcept>`, `<string>`, `<map>`, and `<vector>`.
- Implementation in `cygload.cc`.

## Integration Points
The header is consumed by `cygload.cc` and is tied to the MinGW build target. Its public classes form a small compatibility layer for tests that need to call Cygwin APIs from non-Cygwin code.

## Risks
- The API exposes raw C function pointers and Windows handles, so type mismatches in `get_symbol` can compile but fail at runtime.
- `padding::check` requires connector initialization in the same thread where padding was declared.
- Signal handling is callback-based but not synchronized for arbitrary concurrent map mutation by callers.

## Test/Build Signals
- Header compile success verifies Windows and C++ standard library availability.
- Runtime validation is in `cygload.cc`, especially custom startup, symbol resolution, and signal callback behavior.
