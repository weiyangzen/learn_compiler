# Research: sources/rust/src/tools/clippy/clippy_lints/src/rc_clone_in_vec_init.rs

## Purpose
Implements `RC_CLONE_IN_VEC_INIT`, warning when `vec![elem; len]` repeats a newly-created `Rc`, `Arc`, or weak pointer, because every element shares the same reference-counted allocation.

## Important APIs/Data Structures
The pass uses `VecArgs::hir` to recognize repeat vec macros. `ref_init` detects `Arc::new`, `Rc::new`, and expressions typed as `RcWeak`/`ArcWeak`. `emit_lint` builds two suggestions: initialize each element separately or extract the shared pointer intentionally.

## Control Flow
`check_expr` requires a root macro call, a repeat-vector form, and a recognized reference-counted initializer. It then emits a note and two placeholder suggestions based on snippets for the element and length.

## Dependencies
Uses `clippy_utils` vec macro parsing, macro-root detection, snippets, indentation, diagnostic items, and rustc HIR/type APIs.

## Integration Points
Registered as a standalone late lint. It depends on diagnostic names for `Arc`, `Rc`, `RcWeak`, and `ArcWeak`, so it integrates with rustc's standard-library item tagging.

## Risks
Suggestions contain placeholders because reconstructing arbitrary initializer arguments is hard. The detection is narrow and intentionally focuses on obvious constructor/type patterns.

## Test/Build Signals
Tests should cover `Rc::new`, `Arc::new`, weak pointers, intentional extraction, repeat vec macros from macros, non-reference-counted repeat values, and formatting/indentation of suggestions.
