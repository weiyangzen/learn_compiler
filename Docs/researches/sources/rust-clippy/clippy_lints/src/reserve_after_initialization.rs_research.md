# Research: sources/rust-clippy/clippy_lints/src/reserve_after_initialization.rs

## Purpose
This file implements `RESERVE_AFTER_INITIALIZATION`, which suggests using `Vec::with_capacity(n)` when a vector is created and immediately followed by `reserve(n)`.

## Important APIs/Data Structures
`ReserveAfterInitialization` stores an optional `VecReserveSearcher`. The searcher records the target local id, diagnostic span, source prefix for the initializer, and a captured space hint.

## Control Flow
`check_block` resets pending state. `check_local` starts tracking mutable vector bindings initialized without capacity. `check_expr` also starts tracking assignment-based vector initialization. `check_stmt` consumes the pending searcher: if the next statement is `local.reserve(space_hint)`, it records the hint; otherwise it emits any completed diagnostic. `check_block_post` flushes pending state at block end.

## Dependencies
It uses `get_vec_init_kind`, HIR let/assignment/method-call matching, symbol lookup for `reserve`, source snippets, proc-macro filtering, and suggestion diagnostics.

## Integration Points
This late lint relies on statement traversal order and block boundaries. It integrates with shared vector-initialization classification.

## Risks
The state machine only detects immediate reserve calls and could miss aliases or intervening no-op statements. Suggestions use placeholders because the original type annotation or initializer prefix must be preserved from source snippets.

## Test/Build Signals
Tests should cover `let mut v = vec![]; v.reserve(n)`, `Vec::new`, assignment forms, existing capacity initializers, non-immediate reserve, proc macros, and block-end flushing. Build risks include traversal order or `VecInitKind` API changes.
