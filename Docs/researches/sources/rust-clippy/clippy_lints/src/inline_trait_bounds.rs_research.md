# Research: sources/rust-clippy/clippy_lints/src/inline_trait_bounds.rs

## Purpose
`inline_trait_bounds.rs` implements `INLINE_TRAIT_BOUNDS`. It enforces a style where trait bounds on function or method generics are moved from inline generic parameter syntax into a `where` clause.

## Important APIs/data structures
The stateless `InlineTraitBounds` early pass operates on AST `Fn` nodes before HIR lowering. `lint_fn` collects offending lifetime and type generic parameters with non-empty bounds. `build_predicate_text` reconstructs `T: Bound` text using source snippets.

## Control flow
`check_fn` handles free and associated functions, skipping foreign contexts and external macro signatures. `lint_fn` removes each `: bounds` span from generic parameters, builds predicate strings, then either appends to an existing `where` clause or inserts a new one after the return type or before the default return span. A multipart machine-applicable suggestion performs both removal and insertion.

## Dependencies
The lint depends on rustc AST function/generic structures, early lint APIs, source snippets, and applicability.

## Integration points
`lib.rs` registers it in the early pass array. As an early lint, it cannot rely on type resolution and only covers function/method declarations, not structs, enums, or impl blocks.

## Risks
Complex formatting, comments inside bounds, and empty existing where clauses make source rewriting sensitive. The lint is intentionally syntactic and may not preserve preferred line wrapping.

## Test/build signals
Tests should cover functions, methods, lifetimes, multiple bounds, existing where clauses with and without predicates, return-type and no-return functions, foreign functions, and macro exclusions. Build risks include AST generic span changes.
