# Research: sources/rust/library/coretests/tests/iter/adapters/enumerate.rs

## Purpose
This file tests the `Iterator::enumerate` adapter. It verifies index generation across forward, backward, counted, advanced, folded, and empty-iterator scenarios.

## Important APIs/Data Structures
The tests use `enumerate`, `nth`, `nth_back`, `count`, `advance_by`, `fold`, `try_fold`, `rfold`, `try_rfold`, `next_index`, and `DoubleEndedIterator` behavior.

## Control Flow
Each test pairs values with expected indices, consumes iterators in different directions or with skips, and verifies the index values remain consistent with logical front positions.

## Dependencies
The file depends on `core::iter::*`, `core::num::NonZero`, and unstable features such as `iter_advance_by` and `next_index`.

## Integration Points
It is included by `iter/adapters/mod.rs` and protects index accounting used by many higher-level iterator pipelines.

## Risks
Index overflow, incorrect index after reverse consumption, wrong residual counts from `advance_by`, and broken `next_index` on empty iterators are the key risks.

## Test/Build Signals
Passing tests signal that `enumerate` preserves stable indices across normal and specialized iterator paths.
