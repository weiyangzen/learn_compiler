# Research: sources/rust/library/coretests/tests/iter/adapters/scan.rs

## Purpose
This file tests `Iterator::scan`, which threads mutable state through an iterator and can stop by returning `None`.

## Important APIs/Data Structures
The key API is `scan`, used with a local state value and a closure that updates state while returning optional mapped items.

## Control Flow
The test applies a small accumulation closure over input values, collects or compares outputs, and verifies that stateful transformation proceeds in order until the closure chooses to stop.

## Dependencies
The file depends on `core::iter::*`.

## Integration Points
It is included by `iter/adapters/mod.rs` and validates a stateful adapter often used in parsing and incremental computation.

## Risks
Risks include incorrect state borrowing, closure calls after termination, or wrong yielded values when state updates and output generation interleave.

## Test/Build Signals
Passing tests indicate that `scan` preserves stateful order and termination semantics.
