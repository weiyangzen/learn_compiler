# Research: sources/llvm-project/openmp/tools/omptest/include/OmptTesterStandalone.h

## Purpose
This header declares the standalone ompTest runner used when GoogleTest is not part of the build.

## Important APIs/data structures
Important types are `Error`, `TestCase`, `TestSuite`, `TestRegistrar`, `Registerer`, and `Runner`. Macros `TEST`, `TEST_XFAIL`, and `TEST_TEMPLATE` define cases and register them in suites.

## Control flow
Each macro-defined test case derives from `TestCase` and implements `execImpl`. Static `Registerer` instances add cases to `TestRegistrar`. `Runner` obtains suites from the registrar and executes them, reporting errors, optionally aborting or continuing, and printing a summary.

## Dependencies
It includes `OmptAssertEvent.h`, `OmptAsserter.h`, `OmptTesterGlobals.h`, `<utility>`, and `<vector>`, and relies on unique pointers and strings from transitively included headers.

## Integration points
`OmptTester.h` selects this header under `OPENMP_LIBOMPTEST_BUILD_STANDALONE` and defines a main function that constructs `Runner`.

## Risks
The comments describe the abstraction as crude; it mimics GoogleTest ordering through a vector rather than a map. Static registration order and disabled-test name conventions are important for predictable execution.

## Test/build signals
Standalone test binaries should link without GoogleTest and execute registered suites through `Runner::run`, with expected failures handled through `TEST_XFAIL`.
