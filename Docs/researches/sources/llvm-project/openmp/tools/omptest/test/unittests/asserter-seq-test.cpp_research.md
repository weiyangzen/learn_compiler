# Research: sources/llvm-project/openmp/tools/omptest/test/unittests/asserter-seq-test.cpp

## Purpose
Unit-tests `OmptSequencedAsserter` behavior for default state, notification filtering, event insertion, matching, target groups, sync points, excess events, and assertion suspension.

## Important APIs/Data Structures
Uses a GoogleTest fixture `OmptSequencedAsserterTest` with a `std::unique_ptr<OmptSequencedAsserter>`. It creates expected and observed events through `OmptAssertEvent` factories and checks counters, `AssertMode`, `AssertState`, `NextEvent`, and `AssertionSuspended`.

## Control Flow
Each test constructs events, inserts expected events when needed, sends notifications, then asserts state transitions and counters. The fixture silences logging by raising the logger threshold to critical.

## Dependencies
Depends on `OmptAliases.h`, `OmptAsserter.h`, OMPT constants from `omp-tools.h`, and GoogleTest.

## Integration Points
Directly validates logic implemented in `OmptAsserter.cpp` and helps define its public behavioral contract for sequence assertions.

## Risks
The tests inspect internal fields such as `Events`, `NextEvent`, and `AssertionSuspended`, so private layout changes can require test rewrites. Coverage is focused on sequence assertions; set assertions receive less direct coverage in this file.

## Test/Build Signals
Included in `omptest-unittests` and run by lit's GoogleTest format.
