# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-test-suite.cmake

## Purpose
Provides a CMake cache seed for the Polly llvm-test-suite CI recipe.

## Important APIs/data structures
Sets cache entries for `CMAKE_BUILD_TYPE`, compiler launchers, `LLVM_ENABLE_LLD`, `LLVM_ENABLE_ASSERTIONS`, `LLVM_ENABLE_PROJECTS`, `LLVM_TARGETS_TO_BUILD`, and `LLVM_POLLY_LINK_INTO_TOOLS`.

## Control flow
There is no procedural control flow beyond CMake `set(... CACHE ...)` commands. The file is loaded by CMake with `-C` from the corresponding Python CI script.

## Dependencies
Assumes LLVM CMake consumes the listed cache variables. The Python recipe depends on this file path as `polly/ci/polly-x86_64-linux-test-suite.cmake`.

## Integration points
Centralizes LLVM configure options for the test-suite validation job so the Python driver can focus on build, install, checkout, and test-suite execution.

## Risks
Cache variables are applied before project configuration; stale or renamed LLVM options would silently stop affecting the intended build or produce configure errors.

## Test/build signals
Validated indirectly when `polly-x86_64-linux-test-suite.py` configures LLVM successfully and runs Polly plus llvm-test-suite checks.
