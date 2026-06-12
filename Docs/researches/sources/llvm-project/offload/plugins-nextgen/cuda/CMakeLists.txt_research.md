# Research: sources/llvm-project/offload/plugins-nextgen/cuda/CMakeLists.txt

## Purpose
This CMake file defines how the nextgen CUDA offload plugin library is built, how it chooses between direct CUDA driver linkage and dynamic `dlopen` loading, and when CUDA plugin tests are enabled.

## Important APIs/data structures
- `add_target_library(omptarget.rtl.cuda CUDA)` creates the CUDA target plugin library.
- `target_sources(... src/rtl.cpp)` adds the main CUDA plugin implementation.
- `target_compile_definitions` defines `OFFLOAD_MIN_CUDA_VERSION`.
- `find_package(CUDAToolkit QUIET ...)` probes for a suitable CUDA toolkit.
- The `CUDAToolkit_FOUND` and `LIBOMPTARGET_DLOPEN_PLUGINS` condition selects direct `CUDA::cuda_driver` linkage or the `dynamic_cuda` compatibility source.
- `LIBOMPTARGET_FORCE_NVIDIA_TESTS` lets developers enable tests without automatic GPU detection.

## Control flow
The library is always created and given `src/rtl.cpp`. CMake probes for the CUDA toolkit. If the toolkit is found and CUDA is not configured for dlopen, the target links directly against `CUDA::cuda_driver`. Otherwise it adds `dynamic_cuda` to the include path and compiles `dynamic_cuda/cuda.cpp`, which resolves CUDA driver symbols at runtime.

Testing is enabled when an NVIDIA GPU was detected or the force option is set. In that case, CUDA target triples are appended to `LIBOMPTARGET_SYSTEM_TARGETS`, and the plugin is appended to `LIBOMPTARGET_TESTED_PLUGINS` in the parent scope.

## Dependencies
The build depends on the surrounding offload CMake infrastructure, CUDA toolkit discovery, `OFFLOAD_MIN_CUDA_VERSION_CODE`, `OFFLOAD_MIN_CUDA_VERSION`, `LIBOMPTARGET_DLOPEN_PLUGINS`, and optional GPU detection variables.

## Integration points
This file integrates the CUDA plugin with the common target-library build and test selection. It also determines whether `cuda/dynamic_cuda/cuda.h` shadows CUDA driver declarations for dynamic loading or whether the system CUDA headers/libraries are used through CMake's toolkit target.

## Risks
The comment in the test block has a wording typo, but the behavior is clear. If the toolkit is not found, the dynamic path must provide every CUDA driver API used by `src/rtl.cpp`; missing declarations or wrappers will become compile or runtime symbol-resolution failures. Parent-scope test variables must remain consistent with the broader libomptarget test setup.

## Test/build signals
Build signals include one configuration with `CUDAToolkit_FOUND` and direct `CUDA::cuda_driver` linkage, and another with `cuda` in `LIBOMPTARGET_DLOPEN_PLUGINS` or no toolkit, compiling `dynamic_cuda/cuda.cpp`. Test configuration should show CUDA target triples when `LIBOMPTARGET_FOUND_NVIDIA_GPU` or `LIBOMPTARGET_FORCE_NVIDIA_TESTS` is true.
