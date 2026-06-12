# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-plugin.py

## Purpose
Defines a Linux x86_64 CI recipe for building Polly as a plugin-style project configuration rather than linking Polly into tools.

## Important APIs/data structures
Uses the shared `.ci/buildbot` `worker` interface, CMake command lists, `w.jobs` for lit parallelism, and Ninja build/test steps.

## Control flow
After locating the LLVM source root and importing `worker`, it configures LLVM with `LLVM_ENABLE_PROJECTS=polly;clang`, assertions enabled, X86 only, LLD, static libraries, and `LLVM_POLLY_LINK_INTO_TOOLS=OFF`. It then builds the full default Ninja target and runs `check-polly`.

## Dependencies
Requires Python 3, CMake, Ninja, ccache, LLD, LLVM/Clang/Polly sources, and the worker helper.

## Integration points
Validates Polly when built alongside Clang but not statically linked into LLVM command-line tools.

## Risks
Plugin/loadable behavior depends on build flags and runtime discovery by tests. The recipe only clobbers `llvm.build`, so external caches can influence incremental behavior.

## Test/build signals
Successful `ninja` and `ninja check-polly` indicate this plugin-oriented configuration builds and passes Polly tests.
