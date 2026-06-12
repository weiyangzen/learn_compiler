# Research: sources/rust/src/tools/clippy/clippy_lints/src/vec_init_then_push.rs

## Purpose
This file implements `VEC_INIT_THEN_PUSH`, a performance lint that suggests `vec![...]` when a vector is created and immediately filled with `push` calls.

## Important APIs/Data Structures
- `VecInitThenPush` stores an optional active `VecPushSearcher`.
- `VecPushSearcher` tracks the local binding, initialization kind, declaration/assignment shape, type annotation span, name, diagnostic span, push count, and last push expression.
- `VecInitKind` from `clippy_utils::higher` classifies `Vec::new`, `vec![]`, and capacity-based initialization.

## Control Flow
The pass resets active search at block entry. `check_local` starts tracking mutable `let` bindings initialized with eligible vector creation. `check_expr` starts tracking assignment-based initialization when no search is active. `check_stmt` extends the tracked span across contiguous `push` calls, and any non-push statement flushes diagnostics. At block exit, pending search state is flushed. The diagnostic requires enough pushes for the initialization kind and scans subsequent uses to decide whether the replacement still needs `mut`.

## Dependencies
It uses Clippy diagnostics, vector init classification, path and snippet helpers, local-use visitors, parent expression lookup, HIR statements/expressions/patterns, and type mutability checks.

## Integration Points
The lint integrates with block traversal state and Clippy's `get_vec_init_kind` abstraction. It emits placeholder suggestions because it does not synthesize the actual pushed values into the replacement.

## Risks
Statefulness is per block, so non-contiguous pushes or complex control flow are intentionally not rewritten. Capacity heuristics avoid suggesting `vec![]` when `with_capacity` still communicates or preserves allocation behavior.

## Test/Build Signals
Tests should cover `Vec::new`, `with_capacity` constant and expression capacities, assignment initialization, contiguous and interrupted push runs, later mutable uses, explicit type annotations, and macro contexts. Build failures may follow HIR let/statement shape or vector helper changes.
