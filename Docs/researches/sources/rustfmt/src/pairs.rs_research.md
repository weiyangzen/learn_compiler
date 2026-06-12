# Research: sources/rustfmt/src/pairs.rs

## Purpose
This file formats binary-like pairs and flattened chains of pairs, especially binary expressions. It decides when chained expressions fit on one line and how to break them across lines with the configured separator placement.

## Important APIs/Data Structures
`PairParts` describes prefix, infix, and suffix strings for a pair. `rewrite_all_pairs` handles flattenable chains. `rewrite_pair` handles a single lhs/rhs pair. `FlattenPair` is an internal trait; `PairList` stores flattened nodes, their default rewrites, separators, and span.

## Control Flow
`rewrite_all_pairs` flattens the expression tree, rejects unsuitable let-chain single-line forms, tries `rewrite_pairs_one_line`, then falls back to `rewrite_pairs_multiline`. Multiline formatting computes a nested shape and either keeps a next expression on the current line to avoid an orphan or breaks using front/back separator placement.

## Dependencies
It depends on rustc AST/token types, config indentation and separator options, `Rewrite`, `Shape`, `Spanned`, and string width helpers.

## Integration Points
Expression and pattern/type formatters can call `rewrite_pair` for range-like or operator-like constructs. `patterns.rs` uses it for range patterns via `PairParts::infix`.

## Risks
Flattening only works for binary expressions with the same top operator. The one-line path allows the last expression to be multiline under constrained conditions, which is a visual-quality heuristic. Let-chain rules are special-cased and can be sensitive to AST changes.

## Test/Build Signals
No tests are local. Build/fixture signals should include binary chains, `let` chains, separator-front/back settings, visual vs block indentation, range-like pairs, and multiline RHS block expressions.
