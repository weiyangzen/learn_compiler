# Research: sources/llvm-project/offload/ci/openmp-offload-amdgpu-runtime.py

## Purpose
This CI worker builds and tests the OpenMP/offload runtime stack for AMDGPU using a smaller project set than the Clang/Flang bot.

## Important APIs and Data Structures
It uses the same `.ci/buildbot/worker` wrapper API as the other CI script. Important configuration values include `llvmbuilddir`, `llvminstalldir`, `workerjobs=32`, Release build type, assertions enabled, `LLVM_TARGETS_TO_BUILD=X86;AMDGPU`, and runtime targets `default;amdgcn-amd-amdhsa`.

## Control Flow
The script establishes the source root, imports the buildbot helper, and runs configure, compile, `check-openmp`, `check-offload`, and install steps. Configure and compile halt on failure, while test steps collect results without the explicit halt flag.

## Dependencies
It depends on CMake, Ninja, ccache, Clang, LLD, LLVM, compiler-rt, OpenMP, offload, and AMDGPU runtime support. Test commands set `HSA_ENABLE_SDMA=0`.

## Integration Points
The script is an integration test for the runtime-oriented build path: `LLVM_ENABLE_RUNTIMES=offload;compiler-rt;openmp` and `LLVM_ENABLE_PROJECTS=clang;lld;llvm`. It is complementary to the broader Clang/Flang CI path.

## Risks
Hardware and driver requirements are implicit. The configuration uses a fixed lit timeout and assumes `lld` as default linker. It does not use the AMDGPU cache file, so it can diverge from cache-based builders.

## Test and Build Signals
Successful `check-openmp`, `check-offload`, and install are the key signals. A successful Ninja build confirms that the configured runtime and target matrix is internally consistent.
