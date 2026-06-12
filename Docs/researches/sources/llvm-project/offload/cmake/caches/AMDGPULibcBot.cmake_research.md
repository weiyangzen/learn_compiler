# Research: sources/llvm-project/offload/cmake/caches/AMDGPULibcBot.cmake

## Purpose
This cache preset configures an AMDGPU offload build that includes LLVM libc and libc++ support in the GPU runtime target.

## Important APIs and Data Structures
It sets Release/shared/assertion build options, enables `clang;lld`, enables runtimes `compiler-rt;libunwind;openmp;offload`, targets `host;AMDGPU;SPIRV`, and configures `default;amdgcn-amd-amdhsa` runtime targets. It passes AMDGPU cache files from compiler-rt and libc++ and enables `compiler-rt;openmp;libc;libcxxabi;libcxx` for the AMDGPU runtime.

## Control Flow
The file is a declarative CMake cache loaded at configure time. Duplicate assignment of `LLVM_ENABLE_PER_TARGET_RUNTIME_DIR` reinforces that per-target layout is required.

## Dependencies
It depends on compiler-rt, libc, libcxxabi, libcxx, OpenMP, offload, Clang, LLD, AMDGPU target support, and ccache. The cache file paths rely on the monorepo layout relative to `CMAKE_SOURCE_DIR`.

## Integration Points
This preset integrates offload with GPU libc testing and libc++ runtime builds. `RUNTIMES_amdgcn-amd-amdhsa_LIBC_GPU_TEST_JOBS` provides a specific test concurrency setting for libc GPU tests.

## Risks
The monorepo-relative cache file paths are fragile if the source layout changes. GPU libc and C++ runtime support broaden the failure surface beyond libomptarget itself.

## Test and Build Signals
Successful AMDGPU runtime configuration with compiler-rt, OpenMP, libc, libcxxabi, and libcxx is the key build signal. GPU libc test behavior is influenced by the configured `LIBC_GPU_TEST_JOBS`.
