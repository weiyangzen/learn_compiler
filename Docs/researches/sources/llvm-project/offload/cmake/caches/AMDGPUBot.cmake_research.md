# Research: sources/llvm-project/offload/cmake/caches/AMDGPUBot.cmake

## Purpose
This cache preset defines a shared AMDGPU buildbot configuration for LLVM offload and OpenMP runtime testing.

## Important APIs and Data Structures
It sets cache entries for install prefix, Release build type, shared libraries, ccache launchers, enabled projects (`clang;lld;mlir;flang`), enabled runtimes (`compiler-rt;openmp;offload;flang-rt`), per-target runtime directories, assertions, targets (`host;AMDGPU;SPIRV`), lit args, and AMDGPU runtime target settings.

## Control Flow
There is no procedural control flow beyond CMake `set(... CACHE ...)` assignments. The preset is loaded during CMake configure with `-C`.

## Dependencies
It depends on LLVM monorepo projects and runtimes, ccache, LLD, compiler-rt, OpenMP, offload, Flang runtime support, AMDGPU target support, and lit.

## Integration Points
The AMDGPU Clang/Flang CI script consumes this cache. It establishes the standard bot matrix and ensures `amdgcn-amd-amdhsa` is built as a runtime target with OpenMP.

## Risks
The cache is bot-oriented and hard-codes `/tmp/llvm.install.test`, ccache, and lit parallelism. It enables a broad project set, so changes in MLIR/Flang can break an offload bot even if offload-specific code is healthy.

## Test and Build Signals
Successful configuration with this cache and lit execution using the configured `LLVM_LIT_ARGS` are the main signals. `LIBOMPTEST_BUILD_UNITTESTS=ON` also indicates OpenMP unit tests are expected in the build.
