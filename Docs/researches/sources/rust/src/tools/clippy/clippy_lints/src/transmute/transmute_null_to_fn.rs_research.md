# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_null_to_fn.rs

## Purpose
Implements `TRANSMUTE_NULL_TO_FN`, warning when a known null value is transmuted into a function pointer type.

## Important APIs/Data Structures
`peel_casts` strips cast expressions before analysis. `lint_expr` emits the shared diagnostic and help. The check uses constant evaluation and literal/null-function recognition.

## Control Flow
`check` first requires the destination type to be a function pointer. It peels casts from the argument, then lints constants evaluating to raw pointer zero, direct `ptr::null()` calls, or integer literal zero.

## Dependencies
Uses Clippy constant evaluation, integer literal helper, resolution helpers for `ptr_null`, rustc HIR expression forms, and type `is_fn`.

## Integration Points
Called from `transmute/mod.rs` before broader pointer transmute lints. It flags undefined behavior and recommends `Option<fn()> = None`-style nullable function pointers.

## Risks
The file notes it cannot detect variables known to contain null without MIR const propagation. Only direct known-null expressions are covered.

## Test/Build Signals
Tests should cover `0`, casts of `0`, constants resolving to null raw pointers, `ptr::null()`, non-null pointers, non-function destinations, and variables containing null that should remain unlinted.
