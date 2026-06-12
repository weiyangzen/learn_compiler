# Research: sources/rust/library/alloc/src/collections/vec_deque/tests.rs

## Purpose

This file contains unit tests and benchmarks for the `VecDeque` implementation. It validates ring-buffer behavior across many head positions, lengths, capacities, wrapped layouts, panic paths, and conversion scenarios.

## Important APIs/Data Structures

- Benchmarks cover `push_back`, `push_front`, `pop_back`, `pop_front`, and `retain` variants.
- Tests directly access private `VecDeque` fields such as `head`, `len`, and `capacity` because this module is compiled inside the vec_deque module.
- `VecDequeTester` in `test_extend_impl` compares real deque extension against an expected deque for both generic and `TrustedLen` iterators.
- `CrashTestDummy`, `Panic`, `catch_unwind`, and `struct_with_counted_drop!` support panic-safety and drop-count validation.
- Tests use `WrappedIndex::from_arbitrary_number` to force many physical buffer layouts.

## Control Flow

Many tests use nested loops over capacity, logical length, head offset, and operation index to cover wrapped and contiguous states. Insert, remove, drain, range, split, shrink, and conversion tests repeatedly reset private state, fill the deque with known sequences, run one operation, then assert logical equality and internal bounds.

Contiguity tests construct specific physical layouts, call `make_contiguous`, and assert both `head` and `as_slices` results. Extend tests first fill remaining capacity, force growth, wrap by draining, extend again, clear, and restart. Extract-if tests cover empty, ZST, all false, all true, non-contiguous, complex predicate patterns, and panic during drop or predicate evaluation.

## Dependencies

The test module imports `std::iter::TrustedLen`, `std::panic::{AssertUnwindSafe, catch_unwind}`, all local vec_deque items through `super::*`, `crate::vec::Vec`, and test support from `crate::testing`. Benchmark functions depend on the Rust test harness `test::Bencher`.

## Integration Points

These tests are the primary validation layer for `mod.rs`, `spec_extend.rs`, iterator/drain/extract-if modules, and vec/deque conversions. They intentionally exercise private implementation details, making them useful for detecting ring-buffer invariant regressions that public-only tests could miss.

## Risks

The tests rely on assumptions about capacity behavior, such as capacities around 15 or 16 being sufficient to cover wrap cases and large enough to expose specific layouts. Some paths are reduced under Miri for speed, which lowers exhaustive coverage there. Feature-gated APIs such as unstable front extension and splice may not receive direct coverage in this file. Because tests mutate private fields, they must be updated carefully if representation invariants change.

## Test/Build Signals

Strong signals include successful unit tests for exhaustive insert/remove/range/drain/split/shrink combinations, panic tests for reserve overflow and invalid rotations, conversion tests between `Vec` and `VecDeque`, `TrustedLen` extension tests, and panic-leak tests for `extract_if`. Benchmarks provide performance signals for core deque operations and retention workloads but are not correctness gates by themselves.
