# Research: sources/rust-clippy/clippy_lints/src/rc_clone_in_vec_init.rs

## Purpose
This file implements `RC_CLONE_IN_VEC_INIT`, which warns when `vec![elem; len]` initializes `Rc`, `Arc`, or weak reference-counted pointers. The repeated vector form clones a single pointer instead of creating distinct pointed-to values.

## Important APIs/Data Structures
The pass is `RcCloneInVecInit`. `ref_init` recognizes `Rc::new`, `Arc::new`, and expressions typed as `RcWeak` or `ArcWeak`. `emit_lint` builds two suggestions: initialize each element in a loop or extract the shared reference-counted value to make cloning explicit.

## Control Flow
`check_expr` first confirms the expression is the root of a macro call and parses it as `VecArgs::Repeat(elem, len)`. If `ref_init` identifies the repeated element as a reference-counted constructor or weak value, the lint is emitted on the macro call span.

## Dependencies
It uses `clippy_utils` macro helpers, `VecArgs`, source snippets, indentation utilities, path-segment helpers, diagnostic names, rustc HIR expression/type APIs, and `Symbol`.

## Integration Points
The lint integrates with Clippy's macro-aware vector parsing and rustc diagnostic item names for `Arc`, `Rc`, `Weak` variants.

## Risks
Suggestions contain placeholders because reconstructing constructor arguments exactly is difficult. The lint intentionally flags suspicious semantics, but intentional shared ownership can be valid, so the secondary suggestion documents that case.

## Test/Build Signals
Tests should cover `Rc::new`, `Arc::new`, `Weak`, non-reference-counted values, nested paths, macro spans, and formatting of multiline suggestions. Build sensitivity is mainly around diagnostic symbols and `VecArgs` parsing.
