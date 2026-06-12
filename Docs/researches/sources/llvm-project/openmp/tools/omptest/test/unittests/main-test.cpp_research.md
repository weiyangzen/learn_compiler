# Research: sources/llvm-project/openmp/tools/omptest/test/unittests/main-test.cpp

## Purpose
Provides broad identity checks for `OmptAssertEvent` comparison and supplies the ompTest unit-test main entry via `OMPTEST_TESTSUITE_MAIN()`.

## Important APIs/Data Structures
Uses `OmptAssertEvent` factories for thread, parallel, work, dispatch, task, sync, target, and buffer record events. Aliases `OS` and `OAE` shorten `ObserveState` and `OmptAssertEvent`.

## Control Flow
Each GoogleTest case constructs one or more events and asserts reflexive equality. The final macro expands to the standalone test-suite main definition.

## Dependencies
Depends on `OmptAssertEvent.h`, `OmptAsserter.h`, `OmptTester.h`, `omp-tools.h`, and GoogleTest.

## Integration Points
Complements internal-event tests by checking the public assertion-event wrapper. The main macro integrates GoogleTest execution with the ompTest standalone infrastructure.

## Risks
Most tests are identity-only, so they catch gross equality breakage but not many cross-object mismatch cases. TODO comments show incomplete coverage for several event variants.

## Test/Build Signals
Compiled into `omptest-unittests`; the macro is required for the unit executable to run.
