# Research: sources/llvm-project/mlir/cmake/modules/FindSyclRuntime.cmake

## Purpose
Finds Intel oneAPI/DPC++ SYCL runtime headers and library and exposes them to CMake consumers.

## Important APIs/Data Structures
`SyclRuntime_FOUND`, `SyclRuntime_INCLUDE_DIRS`, `SyclRuntime_LIBRARY`, `SyclRuntime_LIBRARY_DIR`, and imported target `SyclRuntime::SyclRuntime`.

## Control Flow
The module checks `CMPLR_ROOT`, derives the oneAPI root layout based on version and platform, appends include directories, searches for `libsycl`, creates an interface imported target when found, then invokes `find_package_handle_standard_args`.

## Dependencies
Depends on the `CMPLR_ROOT` environment variable, platform-specific oneAPI directory layout, `find_library`, and `FindPackageHandleStandardArgs`.

## Integration Points
Used by MLIR SYCL runner builds and integration tests that need to compile or link against the SYCL runtime.

## Risks
The module assumes Intel compiler environment setup and emits warnings rather than searching broadly when `CMPLR_ROOT` is absent. Version/layout heuristics may fail for nonstandard oneAPI installs.

## Test/Build Signals
Signals are a found `sycl` library, populated include dirs, `SyclRuntime_FOUND=TRUE`, and `find_package_message` status output.
