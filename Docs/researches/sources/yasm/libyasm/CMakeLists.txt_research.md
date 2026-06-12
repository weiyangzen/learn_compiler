# Research: sources/yasm/libyasm/CMakeLists.txt

## Purpose
This CMake file defines the `libyasm` library target, configures target properties for static/shared builds, installs the library, and installs public libyasm headers.

## Important APIs/Data Structures
Important commands are `SET(LIBRARY_OUTPUT_PATH)`, `ADD_LIBRARY(libyasm ...)`, `IF(BUILD_SHARED_LIBS)`, `SET_TARGET_PROPERTIES`, and `INSTALL`. The source list includes core library implementations such as `assocdat.c`, `bc-align.c`, `bc-data.c`, `bytecode.c`, `errwarn.c`, `expr.c`, `module.c` equivalent generated for CMake as `cmake-module.c`, and allocation/string helpers.

## Control Flow
CMake creates the library output in the build root, declares the target and sources, then sets `OUTPUT_NAME "yasm"` and `COMPILE_FLAGS -DYASM_LIB_SOURCE` for shared builds or only the compile flag for static builds. It installs runtime/library/archive artifacts and all listed public headers into `include/libyasm`.

## Dependencies
It depends on the listed C source and header files, configured headers such as `libyasm-stdint.h`, and parent CMake settings for `BUILD_SHARED_LIBS`.

## Integration Points
Frontend CMake targets link against `libyasm`. Public header installation supports downstream consumers. `YASM_LIB_SOURCE` drives export decoration through `libyasm-stdint.h.cmake`.

## Risks
CMake and Automake source lists must stay aligned. The use of raw `COMPILE_FLAGS` is older CMake style and can be harder to compose with target-specific settings. Shared library output name differs from target name, which can confuse scripts that expect `liblibyasm`.

## Test/Build Signals
Signals include successful static and shared CMake builds, installed header verification, frontend linkage, and ABI/export checks on Windows shared builds.
