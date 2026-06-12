# Research: sources/llvm-project/openmp/tools/omptest/test/unittests/internal-event-eq-test.cpp

## Purpose
Tests equality semantics for the internal `Dispatch` event type.

## Important APIs/Data Structures
Creates `internal::Dispatch` values with different `ompt_data_t` payloads, `ParallelData`, `TaskData`, and `ompt_dispatch_t Kind`, then uses `operator==`.

## Control Flow
Four GoogleTest cases check identity equality, same-value equality, inequality for different dispatch kind, and equality despite different non-kind fields.

## Dependencies
Depends on `InternalEvent.h`, OMPT declarations from `omp-tools.h`, and GoogleTest.

## Integration Points
Defines the comparison contract consumed by `OmptAssertEvent::operator==` and the asserters when dispatch events are matched.

## Risks
The test intentionally documents that only `Kind` matters for `Dispatch` equality. If future behavior needs pointer or instance matching, this test will catch the semantic change.

## Test/Build Signals
Built into `omptest-unittests`; failures indicate equality behavior has changed.
