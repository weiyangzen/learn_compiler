# Research: sources/rust/library/core/src/iter/adapters/flatten.rs

## Purpose
Implements `FlatMap`, `Flatten`, and the shared `FlattenCompat` engine for flattening one iterator level or mapping each outer item to an inner iterator before flattening.

## Important APIs/data structures
- `FlatMap<I, U, F>` wraps `FlattenCompat<Map<I, F>, U::IntoIter>`.
- `Flatten<I>` wraps `FlattenCompat<I, I::Item::IntoIter>`.
- `FlattenCompat<I, U> { iter: Fuse<I>, frontiter, backiter }` tracks the outer iterator plus currently active inner iterators at both ends.
- Helper traits `ConstSizeIntoIterator` and `OneShot` specialize size hints and flattening of zero-or-one-item inners.
- Provides `TrustedLen` impls for array flattening and `SourceIter` impls for trusted fused sources.

## Control flow
- Forward `next` drains `frontiter`, then creates new inner iterators from the outer source, and finally drains `backiter` when the outer source is exhausted.
- Reverse `next_back` mirrors that logic from `backiter` and the outer iterator's back.
- `iter_fold`/`iter_try_fold` and reverse variants fold over inner iterators while preserving the active inner iterator on early exit.
- `advance_by` and `advance_back_by` repeatedly advance inner iterators and return any remaining count.
- `OneShot` specializations bypass `frontiter`/`backiter` because each inner iterator can yield at most one item.

## Dependencies
- Uses `Map`, `Fuse`, `Cloned`, `Copied`, `Filter`, `FilterMap`, `Empty`, `Once`, `OnceWith`, `option`, `result`, array iterators, `Try`, and `ControlFlow`.
- Depends on `TrustedFused`, `TrustedLen`, and `SourceIter` for optimized and in-place paths.

## Integration points
- `FlatMap` backs `Iterator::flat_map`; `Flatten` backs `Iterator::flatten`.
- `FlatMap::into_parts` exposes partially consumed state for internal consumers.
- Re-exported from both iterator adapter modules and participates in core iterator public API.

## Risks
- The state machine must preserve active front/back inner iterators across short-circuiting folds; dropping or replacing them incorrectly loses items.
- `TrustedLen` is only sound for const-size array inner iterators where total length can be trusted.
- `SourceIter` requires the outer iterator to be `TrustedFused`; otherwise extracting the source through a `Fuse` wrapper could be unsound.
- Specialization between generic and `OneShot` impls must keep `advance_by(0)` and reverse behavior consistent.

## Test/build signals
- Tests should cover nested empty and non-empty inners, flat_map state recovery, double-ended flattening, one-shot inners such as `Option`, fixed arrays, `advance_by`, and short-circuiting folds.
- Build signals include specialization, `const_iter`, trusted-length impls, and feature stability attributes.
