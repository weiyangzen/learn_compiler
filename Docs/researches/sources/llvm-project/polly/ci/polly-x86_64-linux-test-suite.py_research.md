# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-test-suite.py

## Purpose
Defines CI coverage for Polly optimizations against the external LLVM test-suite after building and installing a Polly-enabled Clang.

## Important APIs/data structures
Uses `worker.run` with a CMake cache file, build/install directories, `w.checkout`, `w.try_delete`, `w.run_command`, and `w.run_ninja`.

## Control flow
The script configures LLVM with `-C polly-x86_64-linux-test-suite.cmake`, builds LLVM, runs `check-polly`, installs LLVM, checks out `llvm-test-suite`, configures it with the just-built Clang/Clang++, passes `-mllvm -polly` in C and C++ flags, builds the suite, then runs `check` with lit output to `report.json`.

## Dependencies
Requires Python 3, worker helper, CMake, Ninja, ccache, network or cached checkout access to `llvm-test-suite`, and a complete LLVM/Polly/Clang build.

## Integration points
Extends beyond Polly unit/regression tests to end-to-end execution of optimized programs in llvm-test-suite.

## Risks
External checkout availability, installed compiler paths, and test-suite variability can make this job more fragile than in-tree checks.

## Test/build signals
Key signals are passing `check-polly`, successful LLVM install, successful test-suite build, and passing `ninja check` in the test-suite build directory.
