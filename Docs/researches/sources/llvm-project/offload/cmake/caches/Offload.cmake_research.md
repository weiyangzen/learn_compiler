# Research: sources/llvm-project/offload/cmake/caches/Offload.cmake

## Purpose
This cache preset configures a general C/C++ offload build for AMDGPU and NVPTX without Flang-specific projects.

## Important APIs and Data Structures
It enables projects `clang;clang-tools-extra;lld`, runtimes `compiler-rt;libunwind;libcxx;libcxxabi;openmp;offload`, per-target runtime directories, and runtime targets `default;amdgcn-amd-amdhsa;nvptx64-nvidia-cuda`. It wires compiler-rt and libc++ cache files and enables compiler-rt, libc, OpenMP, libcxx, and libcxxabi for both GPU targets.

## Control Flow
The file is declarative CMake cache setup loaded during configure.

## Dependencies
It depends on Clang, clang-tools-extra, LLD, compiler-rt, libunwind, libcxx, libcxxabi, OpenMP, offload, libc, AMDGPU, NVPTX, and monorepo-relative cache files.

## Integration Points
This is the generic offload cache for building host plus AMDGPU/NVPTX device runtime stacks. It complements the Flang-specific cache by omitting Flang and MLIR.

## Risks
The cache spans two GPU backends, so availability of CUDA/NVPTX or AMDGPU tooling can affect configure/build success. Relative cache file references can break outside the expected LLVM layout.

## Test and Build Signals
Successful configuration of both GPU runtime targets and subsequent OpenMP/offload lit checks are the relevant signals.
