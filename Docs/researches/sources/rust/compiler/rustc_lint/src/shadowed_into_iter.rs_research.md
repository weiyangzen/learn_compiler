# Research: sources/rust/compiler/rustc_lint/src/shadowed_into_iter.rs

## Purpose

This file implements edition migration lints for `.into_iter()` method calls on arrays and boxed slices. `array_into_iter` warns about Rust 2015/2018 behavior that changes in Rust 2021, and `boxed_slice_into_iter` warns about behavior that changes in Rust 2024.

## Important APIs and Data Structures

`ShadowedIntoIter` is a late lint pass declared with `impl_lint_pass!`. It inspects method calls resolved to the lang item `IntoIterIntoIter`, receiver types, and receiver adjustments. It builds a vector of adjusted receiver types to identify whether the final receiver is `&[T; N]` or `&Box<[T]>` after compatibility adjustments.

Diagnostics use `ShadowedIntoIterDiag` and optional `ShadowedIntoIterDiagSub` variants for removing `.into_iter()` or rewriting to `IntoIterator::into_iter(...)`.

## Control Flow

`check_expr` filters for method calls and confirms the resolved method is `IntoIterator::into_iter`. It records the receiver type and all adjustment target types. If the final adjusted type is a reference to an array and an earlier type was an array, it emits `ARRAY_INTO_ITER` with edition `2021`. If the same pattern holds for boxed slices, it emits `BOXED_SLICE_INTO_ITER` with edition `2024`.

The pass computes a receiver span ancestor in the same syntax context to avoid macro span issues. If the call appears inside a for-loop desugaring, it suggests removing `.into_iter()`. Otherwise, when the original receiver was by value, it may suggest explicit UFCS `IntoIterator::into_iter(receiver)`.

## Dependencies

The implementation depends on HIR expression shapes, type-dependent method resolution, lang item lookup, type adjustments, `Ty::is_array`, `Ty::boxed_ty`, match-source detection for for-loop desugaring, and span context ancestry.

## Integration Points

Both lints are future-incompatible edition migration lints. They integrate with late linting to see method resolution under edition compatibility rules and provide suggestions that disambiguate by-reference versus by-value iteration.

## Risks

The adjusted-type vector logic is tightly coupled to compiler autoderef/autoref behavior for edition compatibility. Macro spans can be empty or cross-context, so suggestions are gated on finding a valid ancestor span. For-loop desugaring detection depends on HIR shapes that may change.

## Test and Build Signals

Tests should cover arrays in Rust 2015/2018, arrays in Rust 2021, boxed slices before Rust 2024, for loops, direct method chains, explicit UFCS alternatives, macro-generated receivers, and cases where `.iter()` is the intended behavior. Build signals include changes to lang item names, adjustment representation, or for-loop desugaring HIR.
