# Research: sources/yasm/frontends/yasm/CMakeLists.txt

## Purpose
This CMake file defines the main `yasm` command-line assembler executable and its generated license data.

## Important APIs/Data Structures
Important commands are `INCLUDE_DIRECTORIES`, `ADD_CUSTOM_COMMAND`, `SET`, `ADD_EXECUTABLE`, `TARGET_LINK_LIBRARIES`, `SET_SOURCE_FILES_PROPERTIES`, and `INSTALL`. The target is `yasm`, and the generated source fragment is `${CMAKE_CURRENT_BINARY_DIR}/license.c`.

## Control Flow
The file adds the current binary directory for generated include access, creates a custom command that runs `genstring.py license_msg license.c COPYING`, writes executables to the build root, and branches on `BUILD_SHARED_LIBS`. Shared builds compile `yasm-plugin.c` and link `libyasm ${LIBDL}`; static builds link `yasmstd libyasm`.

## Dependencies
It depends on Python, `genstring.py`, `COPYING`, `yasm.c`, `yasm-options.c`, optionally `yasm-plugin.c`, libyasm, and standard module target availability.

## Integration Points
The generated `license.c` is included directly by `yasm.c`. Plugin loading is enabled only for shared builds, matching conditional code paths in `yasm.c`.

## Risks
Generated source inclusion makes build-order correctness important. Static and shared module paths have different failure modes: static builds need `yasmstd`, while shared builds need loadable module names and `LIBDL`.

## Test/Build Signals
CMake should generate and build the `yasm` target. Runtime checks include `yasm --help`, `yasm --license`, `yasm -f bin input.asm`, and plugin loading in shared builds.
