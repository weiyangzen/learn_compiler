# Research: sources/llvm-project/mlir/cmake/modules/Findocloc.cmake

## Purpose
Finds Intel `ocloc` executable and library for offline compilation workflows.

## Important APIs/Data Structures
`find_ocloc`, cache variables `OCLOC_EXECUTABLE`, `OCLOC_LIBRARY`, `OCLOC_FOUND`, imported executable target `ocloc`, and imported shared library target `libocloc`.

## Control Flow
The function selects executable/library search suffixes and directories by platform and pointer size, searches package and default paths, sets found/cache variables, and creates imported targets only for artifacts that exist.

## Dependencies
Depends on CMake `find_program`, `find_library`, `OCLOC_PACKAGE_DIR`, and platform variables such as `WIN32` and `CMAKE_SIZEOF_VOID_P`.

## Integration Points
Used by GPU-related MLIR build paths that need Intel's offline compiler executable or library.

## Risks
If `OCLOC_PACKAGE_DIR` is unset, search paths may be narrow before falling back. Imported target names are global and can collide if another package defines them. Finding only one artifact leaves partial variables.

## Test/Build Signals
Signals are status messages for executable/library discovery, cache variables, and imported targets with valid `IMPORTED_LOCATION` properties.
