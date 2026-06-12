# Research: sources/rust/compiler/rustc_arena/src/tests.rs

## Purpose

This file tests and benchmarks `TypedArena<T>` behavior. It validates empty arenas, nested allocation, allocation volume for copy and non-copy values, explicit clearing in tests, and destructor execution for droppable values.

## Important APIs and Data Structures

- Test helper `Point` is a simple copy-like struct used for high-volume allocation and benchmarks.
- Test-only `TypedArena<T>::clear` deallocates all but the longest chunk and reuses the remaining chunk after calling `clear_last_chunk`.
- `Noncopy` contains `String` and `Vec<i32>` to exercise arena allocation of non-copy but droppable aggregate values.
- `DropCounter<'a>` increments a shared `Cell<u32>` in `Drop`, allowing destructor counts to be asserted.
- `SmallDroppable` increments a thread-local `DROP_COUNTER`, testing drop behavior for small droppable values.
- Benchmarks use `test::Bencher` and compare arena allocation against `Box::new` for copy and non-copy cases.

## Control Flow

The tests create fresh `TypedArena` instances, allocate repeated values, and assert either structural state or destructor counts. `test_arena_alloc_nested` allocates an outer enum variant whose closure allocates an inner value from the same arena, exercising reentrant allocation patterns. The test-only `clear` method first drops initialized values in the active chunk, then drains older chunks and destroys their recorded entries. Drop-count tests allocate droppable values inside a scope or before `clear`, then verify that the destructor count matches the number of initialized arena entries.

## Dependencies

The file imports the unstable `test` crate for benchmarks, `std::cell::Cell` for counters, and `super::TypedArena` from the crate implementation. It relies on private access to `TypedArena` internals because it is compiled as an internal test module.

## Integration Points

These tests are directly tied to `TypedArena` internals, especially `chunks`, `entries`, and `clear_last_chunk`. They document expected behavior for compiler allocation patterns: arenas may be initially empty, nested allocations must be safe, clearing should drop values and preserve reuse, and final arena drop must run destructors for initialized objects. The benchmark functions give rough performance comparisons for arena versus heap allocation.

## Risks

Because `clear` exists only in the test module, production users do not receive this API from the listed source. The tests focus on `TypedArena`; they do not directly cover `DroplessArena`, `declare_arena!`, string/slice allocation, fallible iterator allocation, or exact-size dropless iterator fast paths. The allocation-count tests use smaller constants under Miri, which is useful for runtime cost but means stress level differs by configuration.

## Test and Build Signals

The file requires the crate's `cfg(test)` path and `extern crate test`, so it expects a nightly-compatible environment. Passing tests signal correct typed-arena allocation, nested use, clear semantics, and drop accounting. Benchmarks are available through the Rust benchmark harness and are not ordinary correctness tests.
