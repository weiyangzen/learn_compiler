# Research: sources/rust/src/tools/rust-analyzer/crates/tt/src/iter.rs

## Purpose
This file defines `TtIter`, the main iterator/parser helper for token trees. It presents the flat token-tree storage as sibling elements and supplies expectation helpers used when parsing declarative macro definitions.

## Important APIs/Data Structures
`TtIter<'a>` wraps a `TokenTreesView<'a>`. `TtIterSavepoint` captures the current remaining view. `TtElement<'a>` is either `Leaf(Leaf)` or `Subtree(Subtree, TtIter<'a>)`. Expectation methods include `expect_char`, `expect_any_char`, `expect_subtree`, `expect_leaf`, `expect_dollar`, `expect_comma`, `expect_ident`, `expect_ident_or_underscore`, `expect_literal`, `expect_single_punct`, and `expect_glued_punct`. Navigation methods include `peek`, `is_empty`, `next_span`, `remaining`, `flat_advance`, `savepoint`, `from_savepoint`, and `next_as_view`.

## Control Flow
`peek` decodes the current flat token; for a subtree it slices the following `subtree.len` entries into a nested iterator. `Iterator::next` calls `peek` and then skips either one flat leaf or a whole subtree including its header. `expect_glued_punct` consumes one to three punctuation tokens when their spacing and characters form known compound operators. Savepoint restoration computes slice length from pointer differences and panics if the savepoint came from a different representation.

## Dependencies
The file depends on `arrayvec::ArrayVec`, interned symbol constants from `intern::sym`, `span::Span`, token types from `lib.rs`, and `dispatch_ref!` for storage-representation polymorphism.

## Integration Points
Macro-by-example parsing and other token consumers use `TtIter` to parse token streams without exposing the flat storage layout. `TokenTreesView::iter` constructs it, and `TokenTreesView::split` relies on savepoints and `from_savepoint` to create views between separators.

## Risks
`peek_n` is flat and does not respect subtree sibling boundaries, so it is private and used carefully for glued punctuation. Pointer arithmetic in `from_savepoint` assumes both views are slices of the same backing representation. Compound punctuation handling must track Rust token syntax; missed cases affect macro parsing.

## Test/Build Signals
Useful signals include macro parser tests, tests for nested subtree iteration, separator splitting, savepoint/from-savepoint behavior, literal acceptance for `true`/`false`, and glued punctuation forms such as `..=`, `>>=`, `::`, `&&`, and `||`.
