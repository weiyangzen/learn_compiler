# Research: sources/llvm-project/mlir/cmake/modules/FindLevelZeroRuntime.cmake

## Purpose
Finds Intel Level Zero headers and loader library and exposes them as CMake variables and an imported interface target.

## Important APIs/Data Structures
`LevelZeroRuntime_INCLUDE_DIR`, `LevelZeroRuntime_LIBRARY`, `LevelZeroRuntime_LIBRARIES`, `LevelZeroRuntime_LIBRARIES_DIR`, `LevelZeroRuntime::LevelZeroRuntime`, `compare_versions`, and `get_l0_loader_version`.

## Control Flow
The module searches `LEVEL_ZERO_DIR` from CMake or the environment before default paths, builds include/library lists, optionally compiles and runs a small C++ program to query loader version, and calls `find_package_handle_standard_args`.

## Dependencies
Depends on `FindPackageHandleStandardArgs`, CMake `find_path`, `find_library`, `try_run`, Level Zero headers, and `ze_loader`.

## Integration Points
Used by MLIR runner configurations that require Level Zero runtime support, especially GPU-oriented execution paths.

## Risks
Version detection requires compiling and running code, which is problematic for cross-compilation or hosts without accessible devices/loaders. The `compare_versions` branch `elseif(VL2_LEN GREATER VL2_LEN)` appears self-comparing and likely incorrect.

## Test/Build Signals
Signals are `LevelZeroRuntime_FOUND`, populated include/library variables, a usable imported target, and a status message with loader version when queried.
