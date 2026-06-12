# Research: sources/rust/library/coretests/tests/iter/adapters/mod.rs

## Purpose
This module is the adapter-test hub for iterator tests. It declares all adapter submodules and provides shared custom iterator/helper types used by those tests.

## Important APIs/Data Structures
The module defines `NonFused<I>`, `Unfuse<I>`, `Toggle`, `CycleIter<'a, T>`, `CountClone`, and `CountDrop<'a>`. These helpers test post-`None` polling, non-fused behavior, double-ended toggling, cyclic non-fused data access, clone counting, and drop counting.

## Control Flow
Top-level control flow is module declaration. Helper iterators implement `Iterator` and sometimes `DoubleEndedIterator`, with assertions or state mutation in `next` and `next_back` to expose contract violations.

## Dependencies
The file depends on `core::cell::Cell` and all sibling adapter files declared with `mod`.

## Integration Points
It is included by `iter/mod.rs` and is the common test infrastructure for adapter-specific reports in this group.

## Risks
If helper semantics change, many adapter tests can lose coverage or begin asserting the wrong contract. The helpers intentionally model legal but surprising iterator behavior.

## Test/Build Signals
Successful build means all adapter modules resolve. Runtime failures from these helpers are strong signals that an adapter over-polled, double-dropped, or mishandled non-fused inputs.
