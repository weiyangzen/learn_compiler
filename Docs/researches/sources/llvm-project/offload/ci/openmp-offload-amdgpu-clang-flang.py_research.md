# Research: sources/llvm-project/offload/ci/openmp-offload-amdgpu-clang-flang.py

## Purpose
This buildbot worker script configures, builds, tests, and installs an LLVM tree focused on OpenMP offload for AMDGPU with Clang, Flang, MLIR, LLD, and related runtimes.

## Important APIs and Data Structures
The script uses the local `.ci/buildbot/worker` API, especially `worker.run`, `w.step`, `w.run_command`, `w.run_ninja`, `w.in_llvmsrc`, and `w.in_workdir`. It defines `llvmbuilddir` as `llvm.build`, `llvminstalldir` as `llvm.inst`, uses 64 worker jobs, and clobbers both build and install directories.

## Control Flow
The worker computes the LLVM source root from `__file__`, imports the buildbot helper, then runs five steps: configure with CMake and `AMDGPUBot.cmake`, build with Ninja, run `check-openmp`, run `check-offload`, and install. Configure and build halt on failure; tests do not mark `halt_on_fail=True` in this script.

## Dependencies
It depends on CMake, Ninja, ccache, buildbot worker helpers, Clang/Flang-related LLVM source projects, `offload/cmake/caches/AMDGPUBot.cmake`, libquadmath for Flang runtime math, and AMDGPU runtime availability for tests. It sets `HSA_ENABLE_SDMA=0` during test steps.

## Integration Points
This script integrates offload runtime CI with LLVM's buildbot tooling. It drives the cache file in `offload/cmake/caches`, constrains plugins to `amdgpu;host`, and configures the AMDGPU runtime target `amdgcn-amd-amdhsa` with compiler-rt and OpenMP.

## Risks
The script hard-codes high parallelism (`workerjobs=64`) and a lit timeout of 100 seconds, which can be unsuitable on smaller builders. Escaped semicolons in `RUNTIMES_amdgcn-amd-amdhsa_CACHE_FILES` are sensitive to quoting. Tests depend on available AMDGPU hardware/runtime behavior.

## Test and Build Signals
Primary signals are successful CMake configure, full Ninja build, `check-openmp`, `check-offload`, and `install`. The test environment disables HSA SDMA, so failures with SDMA enabled may not be represented.
