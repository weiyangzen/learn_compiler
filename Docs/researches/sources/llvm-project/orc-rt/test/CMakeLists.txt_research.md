# Research: sources/llvm-project/orc-rt/test/CMakeLists.txt

## Purpose
Configures ORC-RT lit-based regression and unit-test suites inside the LLVM build.

## Important APIs and Data Structures
Important build APIs are `include(OrcRTTesting)`, lit site configuration generation, `orc-rt-test-depends`, `add_lit_testsuite(check-orc-rt ...)`, and `add_lit_testsuite(check-orc-rt-unit ...)`.

## Control Flow
CMake generates configured lit files, creates dependency targets, then registers separate lit suites for shell-style regression tests and GoogleTest unit binaries.

## Dependencies
Depends on LLVM's lit/CMake testing infrastructure, ORC-RT build-root variables, and the unit-test target directory produced by `unittests/CMakeLists.txt`.

## Integration Points
This is the bridge from ORC-RT targets into standard LLVM `check-*` workflows.

## Risks
Risks include stale lit substitution variables, missing test dependencies, or suite names diverging from buildbot expectations.

## Test and Build Signals
Build signals are configured lit site files and visible `check-orc-rt` / `check-orc-rt-unit` targets. Test signal is lit discovering both regression tests and GoogleTest binaries.
