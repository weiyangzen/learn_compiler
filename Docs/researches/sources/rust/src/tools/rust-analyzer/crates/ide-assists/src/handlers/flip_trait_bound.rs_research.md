# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/flip_trait_bound.rs

## Purpose

This handler implements the `flip_trait_bound` rewrite assist. It swaps two adjacent type bounds separated by a `+` token in a trait-bound list.

## Important APIs and Data Structures

- `flip_trait_bound(acc, ctx)` is the assist entry point.
- `ast::TypeBoundList` verifies that the `+` token belongs to a bound list.
- `non_trivia_sibling` finds the preceding and following bound nodes.

## Control Flow

The assist requires the cursor to be on a `+` token. It casts the parent to `ast::TypeBoundList`, finds adjacent non-trivia bound nodes, registers a rewrite with the `+` token as target, and swaps the two bound syntax nodes.

## Dependencies

The implementation is syntax-only and depends on AST navigation and `SyntaxEditor`. It does not need HIR because it does not inspect or resolve the bounds.

## Integration Points

The assist is registered as `AssistId::refactor_rewrite("flip_trait_bound")` and participates in current-file syntax rewrites through the standard assist builder.

## Risks

The operation is local and preserves syntax nodes exactly, but it does not reason about formatting beyond existing trivia around the nodes. It also does not special-case bounds whose order may matter to readability, object safety diagnostics, or generated docs. Incomplete bound lists are naturally rejected when adjacent nodes are missing.

## Test and Build Signals

Tests cover target selection, single-bound inapplicability, dyn trait bounds, struct where clauses, trait impls, function generic bounds, function where clauses, lifetime bounds, complex generic paths, and long bound lists.
