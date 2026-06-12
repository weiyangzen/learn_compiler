# Research: sources/yasm/ConfigureChecks.cmake

## Purpose
This CMake include performs platform feature checks and configures generated headers for the Yasm CMake build.

## Important APIs/Data Structures
Important APIs include `CHECK_INCLUDE_FILE`, `CHECK_SYMBOL_EXISTS`, `CHECK_FUNCTION_EXISTS`, `CHECK_LIBRARY_EXISTS`, `CONFIGURE_FILE`, `ADD_DEFINITIONS`, `FindPythonInterp`, and `CHECK_C_COMPILER_FLAG`.

## Control Flow
It detects headers, functions, symbols, `libdl`, Python, compiler warning/standard flags, and MSVC warning suppressions; writes `libyasm-stdint.h` and `config.h`; and adds `-DHAVE_CONFIG_H`.

## Dependencies
Depends on standard CMake check modules, a C compiler, optional `dl` library, Python interpreter, and templates `libyasm-stdint.h.cmake` and `config.h.cmake`.

## Integration Points
Included by top-level `CMakeLists.txt`; its output controls conditional compilation throughout Yasm.

## Risks
The GNU flag block checks `CMAKE_COMPILER_IS_GNUCXX` even though flags are C compiler flags, which may miss some C-only GNU cases. Python is mandatory in this path. Configure results must stay consistent with Autoconf equivalents.

## Test/Build Signals
Configure-time success and generated headers are the primary signals; compiler flag checks determine emitted build flags.
