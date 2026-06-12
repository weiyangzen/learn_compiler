# Research: sources/ninja/CMakeLists.txt

## Purpose

`CMakeLists.txt` is Ninja's CMake build definition. It builds the core object libraries, optional `ninja` executable, browse support, generated lexer/parser sources, unit tests, performance tools, and install target.

## Important APIs and Data Structures

- Options include `NINJA_BUILD_BINARY`, `NINJA_FORCE_PSELECT`, and `NINJA_CLANG_TIDY`.
- Object libraries are `libninja` and `libninja-re2c`.
- `check_platform_supports_browse_mode()` determines whether `src/browse.cc` can be included.
- CMake tests are enabled through `CTest` and `add_test(NAME NinjaTest COMMAND ninja_test)`.
- FetchContent can download GoogleTest v1.16.0 when no package is found.

## Control Flow

CMake configures compiler flags, optional LTO, `ppoll` support, and re2c generation. It assembles platform-specific sources for Windows versus POSIX, builds `ninja` when requested, optionally inlines `browse.py`, enables tests and performance executables under `BUILD_TESTING`, applies AIX/OS400 special flags, and installs the executable.

## Dependencies

The build depends on CMake 3.15+, a C++17 compiler, optional re2c 2+, optional GoogleTest, threads for tests, platform-specific system libraries, and shell support for browse mode detection.

## Integration Points

This is the primary modern build integration used by CI workflows. It overlaps with `configure.py`, and comments note that MSVC compile flag lists should remain synchronized between the two build systems.

## Risks

Generated re2c sources fall back to checked-in files if re2c is unavailable, so edits to `.in.cc` may not affect builds. Browse support detection executes shell code at configure time. CMake and Python build definitions can drift if source lists or flags are not kept in sync.

## Test and Build Signals

Signals include successful CMake configure on target platforms, correct `USE_PPOLL` and browse feature detection, successful `ninja` and `ninja_test` builds, passing `ctest` or direct `ninja_test`, and performance test target compilation.
