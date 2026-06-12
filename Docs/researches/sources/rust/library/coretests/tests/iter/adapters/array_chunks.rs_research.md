# Research: sources/rust/library/coretests/tests/iter/adapters/array_chunks.rs

## Purpose
This file tests the unstable iterator `array_chunks` adapter. It checks type inference, chunk production, remainder handling, clone/drop behavior, size hints, counting, double-ended access, and fold/try-fold paths.

## Important APIs/Data Structures
The tests use `Iterator::array_chunks`, `remainder`, `into_remainder`, `next`, `next_back`, `count`, `fold`, `try_fold`, `rfold`, and `try_rfold`. Shared adapter helpers such as `CountDrop` come from the parent module.

## Control Flow
Tests create iterators over small arrays or ranges, consume them in different directions, and compare produced fixed-size arrays and remainders. Drop-count tests verify partially consumed chunks release elements exactly once.

## Dependencies
The file depends on `core::iter`, `super::*`, and the crate-level `iter_array_chunks` and try-trait features.

## Integration Points
It is loaded by `iter/adapters/mod.rs`, alongside other adapter tests that validate common iterator contracts.

## Risks
Risk centers on partial chunk buffering, drop safety when cloning or abandoning iterators, accurate size hints after mixed forward/backward consumption, and remainder preservation.

## Test/Build Signals
Passing tests indicate that `array_chunks` obeys exact-size, double-ended, remainder, and fold semantics for representative inputs.
