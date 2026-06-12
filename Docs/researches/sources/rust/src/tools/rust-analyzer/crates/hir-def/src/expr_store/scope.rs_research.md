# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/scope.rs

## Purpose

`scope.rs` computes lexical expression scopes for lowered HIR bodies, signature expression stores, and variant field default stores. It records which bindings, labels, block IDs, and macro definitions are visible at each expression so later name resolution and IDE features can walk scope chains.

## Important APIs and Data Structures

- `ScopeId` is an arena index into `ScopeData`.
- `ExprScopes` owns `scopes`, `scope_entries`, and `scope_by_expr`.
- `ScopeEntry` stores a binding name, hygiene ID, and `BindingId`, with public accessors for name and binding.
- `ScopeData` records parent scope, optional `BlockId`, optional loop/block label, optional `MacroDefId`, and an entry range.
- Tracked queries are `body_expr_scopes`, `sig_expr_scopes`, and `variant_scopes`; `ExprScopes::of` dispatches by `ExpressionStoreOwnerId`.
- Lookup APIs include `entries`, `block`, `macro_def`, `label`, `scope_chain`, `resolve_name_in_scope`, `scope_for`, and `scope_by_expr`.

## Control Flow

`new_body` creates a root scope, adds `self` and parameter pattern bindings, then walks the body root. `new_store` creates a root and a child scope per root expression for signature/variant expression stores. `compute_expr_scopes` first assigns the current scope to the expression, then handles constructs that introduce scopes: blocks, unsafe blocks, const expressions, array repeat lengths, loops with labels, closures with parameter bindings, match arms with pattern and guard scopes, `if`/`let` expressions, and macro definitions inside statement lists.

`compute_block_scopes` evaluates initializer and else expressions before adding `let` bindings, because Rust let bindings are not visible in their own initializer. Macro definition statements create parallel normal and const scopes. Block expressions are remapped to their block scope so blocks that only contain items remain discoverable.

## Dependencies

The module depends on `la_arena` arenas and maps, `hir_expand::MacroDefId` and `Name`, `DefDatabase`, expression-store `Body`/`ExpressionStore`/`HygieneId`, HIR `Expr`, `Pat`, `Statement`, `Item`, `BindingId`, `LabelId`, generic params, and variant fields.

## Integration Points

Consumers call `ExprScopes::of` for body, signature, or variant owners. Name resolution can inspect `ScopeEntry` data and hygiene, while block-def-map logic can use `block(scope)` to associate a scope with a lowered `BlockId`. Tests in the same file map syntax marker expressions back through `Body::with_source_map` and verify visible binding order.

## Risks

Scope order and when scopes are split are semantic: changing let, match-guard, closure, const, or array-repeat behavior can leak or hide names. Macro definitions must update both normal and const scopes or const contexts will differ from runtime contexts. `resolve_name_in_scope` returns the first matching entry in the upward chain, so insertion order is observable.

## Test/Build Signals

Unit tests in this file cover lambda, call, method-call, loop, match, shadowing, block, and macro-related visibility by comparing scope-chain names. Broader block scoping and macro-item behavior is exercised by `expr_store/tests/body/block.rs`. Build signals are successful salsa tracked-query compilation and arena-index type consistency.
