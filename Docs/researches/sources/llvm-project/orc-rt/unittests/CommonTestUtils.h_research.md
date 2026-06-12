# Research: sources/llvm-project/orc-rt/unittests/CommonTestUtils.h

## Purpose
Provides shared ORC-RT unit-test helpers for dispatcher stubbing, operation counting, and process-info construction.

## Important APIs and Data Structures
Important types include `NoDispatcher`, `OpCounter<Idx>`, static counters for construction/assignment/destruction, and helper functions for creating test `ExecutorProcessInfo` values.

## Control Flow
Tests include this header to supply inert dispatcher behavior or to count object lifetime operations while exercising containers and expected values.

## Dependencies
Depends on ORC-RT `Error`, `ExecutorProcessInfo`, `TaskDispatcher`, `move_only_function`, futures, and standard size utilities.

## Integration Points
Used by BootstrapInfo, NativeDylibManager, SPSCI, and other unit tests that need common runtime scaffolding.

## Risks
Risks include test helpers diverging from production dispatcher semantics or static counters leaking state between tests if not reset.

## Test and Build Signals
Signals are successful compilation of all dependent tests and stable expectations for helper-driven assertions.
