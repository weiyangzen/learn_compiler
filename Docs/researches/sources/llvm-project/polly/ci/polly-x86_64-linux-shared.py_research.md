# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-shared.py

## Purpose
Defines a Linux x86_64 CI recipe for Polly with `BUILD_SHARED_LIBS=ON` and Polly statically linked into tools.

## Important APIs/data structures
Uses the shared buildbot `worker` API, `llvmbuilddir`, CMake flags for shared libs and static tool integration, and Ninja steps.

## Control flow
The script computes the source root, imports the worker helper, configures LLVM with Polly, Release mode, ccache, X86, LLD, assertions on, shared libs on, no LLVM dylib, and `LLVM_POLLY_LINK_INTO_TOOLS=ON`. It then builds and runs `check-polly`.

## Dependencies
Requires Python 3, CMake, Ninja, ccache, LLD, and the LLVM/Polly source tree.

## Integration points
Tests a hybrid configuration: libraries are built shared, but Polly is still linked into tools when available.

## Risks
Combining `BUILD_SHARED_LIBS=ON` with tool static integration can expose link/interface assumptions not seen in purely static builds.

## Test/build signals
Successful configure, build, and `check-polly` are the expected CI signals.
