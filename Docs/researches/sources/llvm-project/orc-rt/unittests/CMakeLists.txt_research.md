# Research: sources/llvm-project/orc-rt/unittests/CMakeLists.txt

## Purpose
Defines the ORC-RT GoogleTest unit-test target and support shared library.

## Important APIs and Data Structures
Important build APIs are `add_custom_target(OrcRTUnitTests)`, `add_orc_rt_unittest(CoreTests ...)`, `add_library(NativeDylibManagerTestLib SHARED ...)`, and `add_dependencies(CoreTests NativeDylibManagerTestLib)`.

## Control Flow
CMake creates the aggregate unit-test target, compiles many test sources into `CoreTests`, builds a shared dylib fixture, and ensures the test binary depends on that fixture.

## Dependencies
Depends on LLVM's GoogleTest CMake helpers, ORC-RT executor library, test source files, and native shared-library support.

## Integration Points
Feeds the `test/unit/lit.cfg.py` GoogleTest suite and provides the fixture library used by NativeDylibManager tests.

## Risks
Risks include omitting a new test file, fixture library path/name drift, and missing dependencies causing runtime load failures.

## Test and Build Signals
Signals are successful `CoreTests` build and lit discovery under `check-orc-rt-unit`.
