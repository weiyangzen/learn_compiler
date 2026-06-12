# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-shlib.py

## Purpose
Defines a Linux x86_64 CI recipe for Polly with the LLVM dylib enabled and Polly linked into tools.

## Important APIs/data structures
Uses the shared buildbot worker API, CMake flags for `LLVM_BUILD_LLVM_DYLIB=ON`, `LLVM_LINK_LLVM_DYLIB=ON`, and `LLVM_POLLY_LINK_INTO_TOOLS=ON`.

## Control flow
The script configures Release LLVM with Polly, X86 target, LLD, assertions, static project libraries, LLVM dylib build/link enabled, and optional lit jobs. It then runs a full Ninja build and `check-polly`.

## Dependencies
Requires Python 3, CMake, Ninja, ccache, LLD, `.ci/buildbot/worker.py`, and LLVM/Polly source layout.

## Integration points
Exercises the LLVM shared-library tool-linking path for Polly, complementing static and plugin CI configurations.

## Risks
Dylib linking plus tool integration can reveal missing exports, component dependency mistakes, or RPATH issues.

## Test/build signals
Success is measured by configure/build completion and passing `ninja check-polly`.
