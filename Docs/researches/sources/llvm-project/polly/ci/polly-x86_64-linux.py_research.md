# Research: sources/llvm-project/polly/ci/polly-x86_64-linux.py

## Purpose
Defines the baseline Linux x86_64 Polly CI recipe with Clang enabled, assertions on, static libraries, and Polly linked into tools.

## Important APIs/data structures
Uses `.ci/buildbot/worker.py`, `worker.run`, step contexts, CMake command lists, `w.jobs`, and Ninja invocations.

## Control flow
The worker configures LLVM from `llvm/` into `llvm.build` using Release mode, ccache, X86 target, LLD, `LLVM_ENABLE_PROJECTS=polly;clang`, assertions on, static libs, no LLVM dylib, and `LLVM_POLLY_LINK_INTO_TOOLS=ON`. It then builds and runs `check-polly`.

## Dependencies
Requires Python 3, CMake, Ninja, ccache, LLD, LLVM/Clang/Polly sources, and the buildbot worker helper.

## Integration points
This is the standard static linked-into-tools CI lane for Polly and likely the reference configuration for other variants.

## Risks
The unused `llvminstalldir` variable is harmless but suggests the script was derived from install-capable jobs. Incremental builds can retain cache state outside the clobbered build directory.

## Test/build signals
Successful configure/build and `ninja check-polly` are the main signals.
