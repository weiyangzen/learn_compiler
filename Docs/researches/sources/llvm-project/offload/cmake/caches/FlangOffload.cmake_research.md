# Research: sources/llvm-project/offload/cmake/caches/FlangOffload.cmake

## Purpose
This cache preset configures a full Flang-capable offload build for AMDGPU and NVPTX runtime targets.

## Important APIs and Data Structures
It enables projects `clang;flang;mlir;clang-tools-extra;lld`, runtimes `compiler-rt;flang-rt;libunwind;libcxx;libcxxabi;openmp;offload`, per-target runtime directories, and runtime targets `default;amdgcn-amd-amdhsa;nvptx64-nvidia-cuda`. It assigns compiler-rt/libc++ cache files and Flang runtime libc/libc++ providers for each GPU target.

## Control Flow
The file consists of CMake cache assignments consumed during configure.

## Dependencies
It depends on the LLVM monorepo layout, Flang, MLIR, Clang, LLD, compiler-rt, OpenMP, offload, libc, libcxx, libcxxabi, flang-rt, and both AMDGPU and NVPTX target support.

## Integration Points
This preset ties Fortran offload support to both major GPU target families. It integrates Flang runtime components with LLVM-provided libc and libc++ implementations for device runtimes.

## Risks
The target matrix is broad and can fail from CUDA/NVPTX, AMDGPU, Flang, libc, or C++ runtime changes. Relative cache paths assume a specific source tree structure.

## Test and Build Signals
Successful configuration of both `nvptx64-nvidia-cuda` and `amdgcn-amd-amdhsa` runtimes with `flang-rt` is the key signal. Downstream lit tests should cover both C/C++ and Fortran offload paths.
