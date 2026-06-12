# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-shared-plugin.py

## Purpose
Defines a CI recipe for Polly with shared libraries enabled and Polly not linked into tools.

## Important APIs/data structures
Uses the shared `worker.run` context manager, CMake/Ninja commands, `BUILD_SHARED_LIBS=ON`, and `LLVM_POLLY_LINK_INTO_TOOLS=OFF`.

## Control flow
The script configures a Release LLVM build with Polly enabled, X86 target, LLD, assertions on, shared libraries on, LLVM dylib disabled, and optional lit job count. It builds with Ninja and runs `check-polly`.

## Dependencies
Depends on Python 3, CMake, Ninja, ccache, LLD, LLVM source tree, and `.ci/buildbot/worker.py`.

## Integration points
Contributes CI coverage for shared-library builds where Polly is available as a separately linked component/plugin.

## Risks
Shared-library symbol visibility and runtime loader paths can differ from static configurations. Because Clang is not enabled here, tests must be compatible with the chosen project set.

## Test/build signals
Passing `build-llvm` and `check-polly` confirms the shared/plugin configuration is viable.
