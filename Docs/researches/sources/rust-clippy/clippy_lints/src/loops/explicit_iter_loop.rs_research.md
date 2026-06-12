# Research: sources/rust-clippy/clippy_lints/src/loops/explicit_iter_loop.rs

## Purpose
This submodule implements `EXPLICIT_ITER_LOOP`, suggesting `for x in &container` or `&mut container` instead of `.iter()` or `.iter_mut()` where the direct reference iteration is equivalent.

## Important APIs/data structures
The entry point is `check(cx, self_arg, call_expr, msrv, enforce_iter_loop_reborrow)`. `AdjustKind` models receiver rewriting, including borrow, mutable borrow, deref, reborrow, and mutable reborrow. The core predicate is `is_ref_iterable`, which proves that the method result matches the `IntoIterator::IntoIter` projection for a suitable receiver type.

## Control flow
The checker calls `is_ref_iterable`; if it returns an adjustment and type, array MSRV compatibility is checked for by-value and reference array iteration. `is_ref_iterable` resolves the called method, checks it against `IntoIterator`, normalizes associated projections, inspects receiver adjustments, handles copy receivers, box MSRV, mutable reborrows under configuration, and validates candidate replacement receiver types by trait implementation and projection equality. A context-aware snippet is emitted with the selected adjustment prefix.

## Dependencies
The module depends on rustc type normalization, trait implementation queries, `EarlyBinder`, type adjustments, copy checks, MSRV gates for array and box iteration, and source snippets.

## Integration points
`loops/mod.rs` calls this for for-loop arguments named `iter` or `iter_mut`. It uses `Conf::msrv` and `Conf::enforce_iter_loop_reborrow` from the outer `Loops` pass.

## Risks
This lint touches ownership and borrow semantics, so the implementation avoids cases where projection equality cannot be proven. MSRV gates prevent suggesting syntax unavailable to the configured Rust version. Reborrow suggestions are configuration-sensitive.

## Test/build signals
Tests should cover `Vec`, slices, arrays across MSRV boundaries, `Box` iteration, copy types, mutable references, reborrow enforcement, projection mismatch false negatives, and macro-expanded arguments.
