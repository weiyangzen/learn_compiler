# Research: sources/llvm-project/orc-rt/unittests/BootstrapInfoTest.cpp

## Purpose
Tests construction and default population of executor bootstrap information.

## Important APIs and Data Structures
Uses `BootstrapInfo`, `Session`, `TaskDispatcher`, `CommonTestUtils`, process info, symbol/value maps, and builder callbacks.

## Control Flow
Tests construct bootstrap info directly, call `CreateDefault` with normal and custom builders, check process info delegation, verify expected session/SPSCI symbols, and validate builder error propagation.

## Dependencies
Depends on ORC-RT bootstrap/session headers, a no-op dispatcher test helper, and GoogleTest.

## Integration Points
Validates the data passed to `Session::attach` and the default symbol-table contract for executor startup.

## Risks
Risks include default symbol omissions, ignored builder failures, and mutable symbol/value maps breaking after construction.

## Test and Build Signals
Signals are passing `BootstrapInfoTest.*` cases in ORC-RT unit tests.
