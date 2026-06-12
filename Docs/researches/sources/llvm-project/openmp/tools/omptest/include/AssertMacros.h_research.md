# Research: sources/llvm-project/openmp/tools/omptest/include/AssertMacros.h

## Purpose
This header provides user-facing macros for declaring expected OMPT events, excluded events, assertion modes, logging settings, event suppression, and synchronization points in ompTest tests.

## Important APIs/data structures
Key macros include `OMPT_ASSERT_SET*`, `OMPT_ASSERT_SEQUENCE*`, `OMPT_ASSERT_SEQUENCE_SUSPEND`, `OMPT_ASSERT_SEQUENCE_ONLY`, mode macros for strict/relaxed operation, enable/disable macros for set/sequence/report listeners, permit/suppress macros, log-level/format macros, and `OMPT_ASSERT_SYNC_POINT`.

## Control flow
Most macros construct `OmptAssertEvent::EventTy(...)` objects with name, group, and `ObserveState`, then insert them into `SetAsserter` or `SequenceAsserter`. Sync-point handling flushes traced devices and forwards the sync point name to `OmptCallbackHandler`.

## Dependencies
The header assumes the including test context defines `SetAsserter`, `SequenceAsserter`, `EventReporter`, `AssertMode`, `OmptAssertEvent`, `OmptCallbackHandler`, and `flush_traced_devices`.

## Integration points
It is included by `OmptTester.h` and the GoogleTest variant, making these macros the primary test-authoring API over the lower-level assertion classes.

## Risks
The macros are not standalone C++ constructs; they depend on specific variable names in the test fixture. Missing semicolon discipline or unexpected macro arguments can produce hard-to-read compile errors.

## Test/build signals
Tests compile when the active fixture provides the expected asserter members. Runtime failures are signaled through the asserters' state checks during teardown.
