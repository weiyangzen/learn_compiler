# Research: sources/llvm-project/offload/test/lit.cfg

## Purpose
Configures the main offload lit test suite: suffixes, substitutions, feature detection, compile/run helpers, environment handling, and target-specific availability.

## Important APIs/Data Structures
- lit `config`, `lit.formats.ShTest`, feature sets, substitutions, and environment mutation.
- Compile/run/check substitutions used by `RUN:` lines throughout the test tree.

## Control Flow
The config imports site values, sets test format and suffixes, builds compiler/runtime command substitutions, adds target features based on configured devices, and prepares environment variables for test execution.

## Dependencies
- Python lit infrastructure, site configuration from CMake, LLVM tools, Clang, FileCheck, and offload runtime libraries.
- All listed tests depend on substitutions or features configured here.

## Integration Points
- Central harness for API, env, JIT, libc, mapping, and input-driven tests.
- Feature names such as `gpu`, `libc`, `amdgpu`, `nvptx`, and `intelgpu` gate tests.

## Risks
- Substitution drift can invalidate many tests.
- Environment propagation can hide host-machine differences.
- Feature detection must match actual plugin/device support.

## Test/Build Signals
lit successfully loading this config and expanding substitutions is the build signal; individual source files provide runtime checks.
