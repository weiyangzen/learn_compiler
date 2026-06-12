# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_on_single_or_empty_collections.rs

## Purpose
Finds `.iter()`, `.iter_mut()`, and `.into_iter()` on empty or single-element array/`Option` literals and suggests `std/core::iter::empty()` or `iter::once(...)`.

## Important APIs/Data Structures
The file defines `IterType` with `ref_prefix()` for `&`, `&mut`, or by-value suggestions. `is_arg_ty_unified_in_fn` detects contexts where replacing the expression could interact with generic unification.

## Control Flow
`check` identifies empty arrays, one-element arrays, `None`, and `Some(x)` receivers, maps the method name to an `IterType`, and determines whether the expression is in a type-unified context. If unification risk is detected, it returns. Otherwise it uses `std_or_core` and emits either `ITER_ON_SINGLE_ITEMS` with `iter::once(...)` or `ITER_ON_EMPTY_COLLECTIONS` with `iter::empty()`.

## Dependencies
Uses Clippy helpers for `Option` detection, expression use-site analysis, function signature extraction, and source snippets. It depends on rustc HIR parent nodes and type predicates.

## Integration Points
Called from method analysis for iterator methods on literal collections. It coordinates with MSRV-independent standard/core path detection.

## Risks
The replacement can change inferred types in generic contexts, so the file contains explicit unification guards. Applicability is `MaybeIncorrect`.

## Test/Build Signals
Tests should cover arrays, `Some`/`None`, `iter_mut`, `into_iter`, function calls, method calls, matches, lets with type ascriptions, and inference-sensitive contexts.
