# Research: sources/rust/library/core/src/iter/adapters/array_chunks.rs

## Purpose
This file implements the unstable `ArrayChunks<I, N>` iterator adapter, which groups an iterator into non-overlapping arrays of exactly `N` items and preserves any final incomplete remainder for later retrieval.

## Important APIs/data structures
`ArrayChunks<I, const N: usize>` stores `iter: I` and `remainder: Option<array::IntoIter<I::Item, N>>`. `new` asserts `N != 0`. `into_remainder` exhausts the adapter if needed and returns at most `N - 1` leftover elements. Implementations cover `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedFused`, `SourceIter`, and `InPlaceIterable`. `SpecFold` specializes `fold` for `TrustedRandomAccessNoCoerce`.

## Control flow
Forward iteration calls `try_fold` with an early break in `next`, and `try_fold` repeatedly uses `self.iter.next_chunk()`. On incomplete chunks it stores the remainder exactly once and finishes. Backward iteration first calls `next_back_remainder` to remove the tail elements that do not fit a full chunk, then iterates reversed chunks and reverses each chunk back into forward order. The specialized fold indexes trusted-random-access iterators in fixed `N` groups without producing a stored remainder because `self` is consumed.

## Dependencies
The file depends on `crate::array`, `ByRefSized`, `SourceIter`, `FusedIterator`, `InPlaceIterable`, `TrustedFused`, `TrustedRandomAccessNoCoerce`, `NonZero`, and `Try`/`ControlFlow` helpers. It relies on unstable iterator features such as `next_chunk`, specialization, trusted random access, and in-place iteration metadata.

## Integration points
`Iterator::array_chunks` constructs this adapter from the broader iterator module. It composes with exact-size and double-ended iterators, exposes remainders as `array::IntoIter`, and participates in in-place collection optimizations through `SourceIter` and `InPlaceIterable`.

## Risks
`N == 0` would be nonsensical and is guarded at construction. Remainder handling is subtle: overwriting an existing remainder after exhaustion would lose data or change repeated-call behavior. The double-ended implementation trusts `ExactSizeIterator::len`; an incorrect upstream implementation can make the unchecked `unwrap_err_unchecked` assumption invalid. Trusted random access specialization must not duplicate or skip elements.

## Test/build signals
Tests should cover exact multiples, incomplete tails, `into_remainder` before and after partial consumption, zero-size chunk panic, forward/backward/mixed iteration, exact-size length reporting, fused behavior, and trusted-random-access fast paths. Optimization tests can validate in-place iteration metadata and generated code for slice-like iterators.
