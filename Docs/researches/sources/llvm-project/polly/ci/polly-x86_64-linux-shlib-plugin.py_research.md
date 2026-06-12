# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-shlib-plugin.py

## Purpose
Defines CI coverage for Polly with the LLVM shared dylib enabled and Polly not linked into tools.

## Important APIs/data structures
Uses `worker.run`, CMake configure arguments, `LLVM_BUILD_LLVM_DYLIB=ON`, `LLVM_LINK_LLVM_DYLIB=ON`, and `LLVM_POLLY_LINK_INTO_TOOLS=OFF`.

## Control flow
The script configures a Release X86 LLVM build with Polly, assertions, LLD, static project libs, LLVM dylib build/link enabled, and optional lit parallelism. It builds with Ninja and invokes `check-polly`.

## Dependencies
Depends on Python 3, the buildbot worker helper, CMake, Ninja, ccache, LLD, and LLVM/Polly sources.

## Integration points
Validates the plugin-style Polly configuration when LLVM components are linked through the LLVM shared library.

## Risks
LLVM dylib configurations are sensitive to exported symbols and component linkage. Plugin loading may fail differently than in non-dylib builds.

## Test/build signals
Passing `ninja` and `ninja check-polly` indicates the shlib-plugin configuration links and tests correctly.
