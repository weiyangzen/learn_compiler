# Research: sources/rust-clippy/clippy_lints/src/vec_init_then_push.rs

## Purpose

`vec_init_then_push.rs` implements the `VEC_INIT_THEN_PUSH` performance lint. It detects a newly created `Vec` followed immediately by a sequence of `push` calls and suggests using `vec![..]`.

## Important APIs and Data Structures

- `VecInitThenPush` stores an optional active `VecPushSearcher`.
- `VecPushSearcher` tracks the local vector binding, initialization kind, source span, push count, last push expression, optional let type annotation, and whether the initialization came from `let` or assignment.
- `get_vec_init_kind()` classifies `Vec::new`, `vec![]`, and capacity-based constructors.

## Control Flow

`check_block()` resets state at block entry. `check_local()` starts tracking mutable let bindings initialized as vectors, excluding expression capacities. `check_expr()` starts tracking assignment-based initialization when no search is active. `check_stmt()` consumes the active searcher: consecutive `local.push(_)` statements increment the count and extend the diagnostic span, while any other statement triggers `display_err()`. At block exit, any remaining searcher is reported. `display_err()` applies capacity and minimum-push thresholds, scans later uses for mutability needs or immediate extensions, and emits a placeholder `vec![..]` suggestion.

## Dependencies

The lint depends on Clippy high-level vector initialization parsing, local-use visitors, parent-expression lookup, snippets, HIR statements/expressions/patterns, type adjustment mutability, and diagnostic suggestions.

## Integration Points

It is a stateful late pass tied to block and statement traversal order. It uses Clippy's vector initialization helpers so it stays aligned with other vector lints.

## Risks

Only immediate push sequences are considered. The suggestion uses placeholders rather than reconstructing every pushed expression, so it is not machine-applicable. Mutability analysis after the push sequence is conservative but necessary to preserve later mutable uses. State reset per block can miss patterns split by nested blocks.

## Test and Build Signals

Tests should cover `Vec::new`, `Vec::with_capacity`, assignment initialization, typed lets, fewer than threshold pushes, exact capacity thresholds, later `extend` or mutable uses, non-push intervening statements, macro expansions, and nested blocks. Build signals include HIR traversal ordering and vector helper compatibility.
