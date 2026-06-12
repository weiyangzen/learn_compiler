# Research: sources/rust/library/core/src/ops/index_range.rs

## Purpose

`index_range.rs` defines `IndexRange`, an internal `usize` range optimized for indexing paths. Unlike a general `Range<usize>`, it maintains the invariant `start <= end`, allowing unchecked arithmetic and tighter iterator loops.

## Important APIs/Data Structures

- `IndexRange { start: usize, end: usize }`, crate-private.
- Constructors: unsafe `new_unchecked(start, end)` and safe `zero_to(end)`.
- Accessors: `start`, `end`, and optimized `len`.
- Internal movement helpers: `next_unchecked` and `next_back_unchecked`.
- Split helpers: `take_prefix(n)` and `take_suffix(n)`.
- Iterator impls: `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, unsafe `TrustedLen`, and `FusedIterator`.

## Control Flow

The invariant is established either by `zero_to` or by the caller of `new_unchecked`, which is checked through `ub_checks::assert_unsafe_precondition!`. `len` uses unchecked subtraction because `end - start` cannot underflow. Forward and backward iteration first check `len() > 0`, then use unchecked increment or decrement helpers. `try_fold` and `try_rfold` assert the invariant to the optimizer and loop while `start != end`, allowing early exit through the generic `Try` return type.

`take_prefix` and `take_suffix` remove up to `n` elements from one end and return them as a new `IndexRange`; these support `advance_by` and `advance_back_by`, which return a `NonZero<usize>` remainder on short advancement.

## Dependencies

The file depends on `crate::iter::{FusedIterator, TrustedLen}`, `crate::num::NonZero`, `crate::ops::{NeverShortCircuit, Try}`, `crate::ub_checks`, intrinsics for unchecked arithmetic, and `crate::hint::assert_unchecked`.

## Integration Points

This is reexported crate-internally by `ops::mod.rs` and is intended for slice/indexing internals that need a canonical non-degenerate range of indices. It also integrates with `try_trait.rs` through `Try` and `NeverShortCircuit` to implement both fallible and infallible fold variants efficiently.

## Risks

All optimizations rely on `start <= end`. A caller violating `new_unchecked`'s precondition can trigger library UB and invalidate unchecked arithmetic. `TrustedLen` is unsafe to implement and depends on `len` always being exact. Changes to `take_prefix` or `take_suffix` must preserve the invariant for both the returned range and the remaining range.

## Test/Build Signals

Signals include iterator tests for forward and backward traversal, exact size hints, `advance_by` and `advance_back_by` shortfall reporting, `try_fold` and `try_rfold` short-circuit behavior, fused behavior after exhaustion, and debug/UB-check coverage for invalid `new_unchecked` calls. Optimization-sensitive builds should verify no extra overflow checks regress key indexing loops.
