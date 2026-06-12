# Research: sources/llvm-project/openmp/tools/omptest/include/OmptTester.h

## Purpose
This is the main public include for writing ompTest tests. It aggregates assertion, logging, alias, callback, and runner headers, then selects either standalone or GoogleTest integration.

## Important APIs/data structures
The main API exposed here is `OMPTEST_TESTSUITE_MAIN()`, which expands to a standalone `Runner` main or a GoogleTest `InitGoogleTest`/`RUN_ALL_TESTS` main depending on `OPENMP_LIBOMPTEST_BUILD_STANDALONE`.

## Control flow
Preprocessor selection controls which runner header is included. In standalone mode, the generated main constructs `Runner` and calls `run`. In GoogleTest mode, it initializes GoogleTest and runs all registered tests.

## Dependencies
It includes ompTest headers plus standard C++ headers such as `<cassert>`, `<iostream>`, `<memory>`, `<string>`, `<thread>`, `<unordered_set>`, and `<vector>`. It conditionally includes `OmptTesterStandalone.h` or `OmptTesterGoogleTest.h`.

## Integration points
Test source files include this header to get assertion macros, aliases, test definitions, and an appropriate test-suite main for the configured build mode.

## Risks
The build-mode macro must match how `omptest` was compiled. Mismatched standalone/GoogleTest usage can select the wrong fixture and produce link or symbol errors.

## Test/build signals
Successful test compilation confirms the selected runner headers and dependencies are available. Runtime execution goes through either the standalone runner or GoogleTest.
