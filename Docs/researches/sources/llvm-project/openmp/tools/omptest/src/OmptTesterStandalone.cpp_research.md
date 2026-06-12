# Research: sources/llvm-project/openmp/tools/omptest/src/OmptTesterStandalone.cpp

## Purpose
Implements the standalone ompTest unit-test runner: registering test cases, running suites, subscribing asserters/reporters, and printing a compact result summary.

## Important APIs/Data Structures
Key types are `TestCase`, `TestSuite`, `TestRegistrar`, `Registerer`, and `Runner`. `TestCase::exec` owns the main execution contract around `SequenceAsserter`, `SetAsserter`, `EventReporter`, `ExpectedState`, `ResultState`, and returned `Error`.

## Control Flow
`TestCase::exec` skips disabled cases, subscribes listeners, calls `execImpl`, flushes traced devices, clears subscribers, checks both asserters, and maps expected/actual pass/fail states to `Error.Fail`. `Runner::run` iterates suites and cases, invokes setup/teardown, reports errors, and prints summary.

## Dependencies
Depends on `OmptTesterStandalone.h`, `OmptCallbackHandler.h`, trace flushing from `OmptTester`, C++ streams, containers, algorithms, and ownership utilities.

## Integration Points
Used by the standalone build mode and `OMPTEST_TESTSUITE_MAIN` macro in unit tests. Coordinates with `OmptCallbackHandler` and the OMPT tracing hooks from the tool implementation.

## Risks
`Registerer` prints registration during static initialization, which can be noisy. `reportError` and `abortOrKeepGoing` are currently empty, so error policy is summary-only. `clearSubscribers` triggers replay before clearing, which inherits replay move-semantics risks.

## Test/Build Signals
Exercised by `main-test.cpp` through the standalone test-suite main. Output summary distinguishes `PASS`, `XFAIL`, `FAIL`, `UPASS`, and disabled cases.
