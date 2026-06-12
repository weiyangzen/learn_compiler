# Research: sources/rust/src/tools/clippy/clippy_lints/src/reserve_after_initialization.rs

## Purpose
Implements `RESERVE_AFTER_INITIALIZATION`, suggesting `Vec::with_capacity(n)` when a vector is created and immediately followed by `reserve(n)`.

## Important APIs/Data Structures
`ReserveAfterInitialization` stores an optional `VecReserveSearcher`. The searcher tracks the local id, diagnostic span, preserved initialization prefix, and captured space hint.

## Control Flow
`check_block` resets state. `check_local` starts tracking mutable vector initializations. `check_expr` also starts tracking assignment-based initializations. `check_stmt` consumes the next statement: if it is `local.reserve(hint)`, it records the hint; otherwise it emits any pending diagnostic. `check_block_post` flushes pending state.

## Dependencies
Uses `get_vec_init_kind`, snippets, rustc HIR local/path resolution, macro/proc-macro filtering, and lint-context source maps.

## Integration Points
Registered with `impl_lint_pass`. It shares vector initialization classification with other Clippy vector lints and relies on statement traversal order.

## Risks
The lint is intentionally adjacent-statement based and may miss control-flow-separated reserve calls. Suggestions use placeholders because type annotations/imports may need manual cleanup.

## Test/Build Signals
Tests should cover `let mut v = Vec::new(); v.reserve(n);`, `vec![]`, assignment initialization, already-with-capacity initializers, non-adjacent statements, macro/proc-macro spans, and block-end flushing.
