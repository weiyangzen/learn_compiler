# Research: sources/llvm-project/offload/liboffload/CMakeLists.txt

## Purpose
This CMake file builds the new `LLVMOffload` shared library and installs its generated public headers.

## Important APIs/Data Structures
The central build target is `LLVMOffload`, composed from `src/OffloadLib.cpp` and `src/OffloadImpl.cpp`. It depends on `OffloadAPI` and `PluginErrcodes`, links either the monolithic `LLVM` dylib or `FrontendOpenMP` and `Support`, and links every configured `omptarget.rtl.${plugin}` plugin.

## Control Flow
Configuration first adds the `API` subdirectory, defines the shared library, attaches generated dependencies, resolves LLVM libraries, appends plugin libraries, optionally applies the version script, sets include paths and compile/link flags, defines debug macros, and installs both the shared object and generated API headers.

## Dependencies
Dependencies include generated API headers in the binary tree, shared offload include directories, nextgen plugin common includes, configured plugin targets, LLVM component libraries, and the `exports` version script when supported.

## Integration Points
This target is the build container for the TableGen API descriptions and `OffloadImpl.cpp` implementations. It integrates directly with the same plugin targets used by libomptarget, but exposes the `OffloadAPI.h` and `OffloadPrint.hpp` install interface under `include/offload`.

## Risks
The library links plugins privately, so plugin target availability and link order can affect final symbols. The RPATH assumes plugins are adjacent to the library. Generated include paths are mandatory; missing `OffloadAPI` generation will break compilation.

## Test/Build Signals
Successful configuration should show `LLVMOffload` depending on `OffloadAPI` and installing `OffloadAPI.h`/`OffloadPrint.hpp`. Build validation should include shared-library link checks with at least one configured plugin and a version-script-capable platform path.
