# Research: sources/rust/library/alloctests/tests/vec_deque.rs

## Purpose

This file is the broad allocation-library regression suite for `std::collections::VecDeque`. It exercises the deque as a ring buffer, validating logical order across front/back insertion, wraparound, growth, draining, splicing, rotation, zero-sized types, fallible reservation, and panic paths that could otherwise leak or double-drop elements.

## Important APIs/Data Structures

The central API under test is `VecDeque<T>` and its methods: `push_front`, `push_back`, `pop_front`, `pop_back`, indexing, ranges, `reserve`, `reserve_exact`, `try_reserve`, `try_reserve_exact`, `as_slices`, `as_mut_slices`, `append`, `drain`, `retain`, `extend`, `extend_front`, `prepend`, `extend_from_within`, `prepend_from_within`, `truncate_front`, `rotate_left`, `rotate_right`, `binary_search`, `partition_point`, and `splice`. Helper types include `Taggy`, `Taggypar`, and `RecCy` for generic behavior; `DropCounter` and `CloneTracker` for drop/clone accounting; and `struct_with_counted_drop!` for panic/drop leak checks.

## Control Flow

The file is organized as independent `#[test]` functions. Early tests establish basic order and capacity behavior, then iterator and trait tests check `Iter`, `IterMut`, `IntoIter`, equality, ordering, hashing, formatting, and array comparison. Middle sections focus on allocation and memory behavior: growth paths, reserve overflow detection, `append` permutations, and panic during drop/drain/truncation. Later tests cover more specialized APIs such as rotations, fallible folds, binary search over split buffers, zero-sized values, front truncation, cloning from internal ranges, front extension specializations, and splice edge cases.

## Dependencies

The tests use `core::cell::Cell`, `core::num::NonZero`, `std::assert_matches`, `std::collections::TryReserveErrorKind`, `std::collections::VecDeque`, `std::collections::vec_deque::Drain`, `std::panic::{catch_unwind, AssertUnwindSafe}`, and local test helpers from `crate::hash` and `crate::testing::macros::struct_with_counted_drop`.

## Integration Points

This suite integrates with Rust's `alloctests` harness and indirectly guards the implementation in the standard library's `VecDeque` module. The tests are especially important for unsafe implementation internals: physical buffer layout, head/tail movement, spare capacity reuse, drop order, and behavior after partially completed operations. Several tests are conditional for Miri or panic-unwind support, so the same file participates in multiple validation modes with different expectations.

## Risks

High-risk areas are ring-buffer wraparound, capacity growth from non-power-of-two requests, reservation arithmetic near `isize::MAX`, zero-sized type capacity semantics, clone panic recovery, and forgotten `Drain`/`Splice` values. A logical-order assertion may pass while the physical layout is wrong, so many tests intentionally inspect `as_slices` and pointer/capacity reuse. Panic tests depend on unwinding; aborting panic configurations ignore those checks.

## Test/Build Signals

Success means the standard allocation tests can compile with unstable APIs used by the Rust test suite and all `#[test]` cases pass under the selected panic strategy. Miri runs skip OOM-signaling tests and reduce exhaustive append permutations. Strong signals include correct drop counts after unwind, no capacity-overflow misclassification, stable `as_slices` layouts after wrapping operations, and correct behavior for newly added APIs such as `prepend_from_within`, `extend_front`, and `splice`.
