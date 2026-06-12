# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/tests/main.rs

## Purpose
This file is the core behavior test suite for `TextSize` and `TextRange`.

## Important APIs/Data Structures
Helpers `size` and `range` convert `u32` and `Range<u32>` into `TextSize` and `TextRange`. Tests cover summation, arithmetic, checked arithmetic, range containment, intersection, covering, offset covering, and point containment.

## Control Flow
Each test constructs small ranges and compares method/operator results against expected values. Boundary behavior is explicit: `contains` excludes the end offset, while `contains_inclusive` includes it.

## Dependencies
It depends on `std::ops` and `text_size::*`.

## Integration Points
These tests validate the public API implemented in `size.rs` and `range.rs`.

## Risks
The tests cover representative small values but not arithmetic overflow panics or UTF-8 string-boundary indexing. Any semantic change to intersection of touching ranges must update tests.

## Test/Build Signals
Run with `cargo test -p text-size`. Failures identify regressions in arithmetic or range logic.
