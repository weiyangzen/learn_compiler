# Research: sources/rust/src/tools/rustfmt/src/pairs.rs

## Purpose
This file formats binary-like pairs and flattened chains of pairs, mainly binary expressions. It decides when a pair chain can stay on one line and when separators and operands need multiline layout.

## Important APIs/data structures
`PairParts` stores prefix, infix, and suffix strings. `rewrite_all_pairs` formats a flattened pair list. `rewrite_pair` handles a single left/right pair. `PairList` stores operands, their default rewrites, separators, and span. `FlattenPair` abstracts flattening for AST nodes.

## Control flow
`rewrite_all_pairs` flattens an expression tree into a `PairList`, tries one-line formatting, and falls back to multiline formatting. The multiline path chooses block or visual indentation, emits separators according to `binop_separator`, and avoids orphaned operators when possible.

## Dependencies
The file uses rustc AST expression kinds, `Rewrite`, `Shape`, `Spanned`, `IndentStyle`, `SeparatorPlace`, and width helpers such as `first_line_width`, `last_line_width`, and `trimmed_last_line_width`.

## Integration points
Expression formatting uses this for binary expression trees and range pattern formatting reuses `rewrite_pair`. It shares separator placement configuration with list and pattern formatting.

## Risks
Flattening only combines operators with the same top-level operator, so precedence and associativity assumptions matter. Let chains have special handling, and multiline RHS rewrites can interact poorly with width budgets.

## Test/build signals
Signals include binary expression formatting, long boolean chains, let chains, configured front/back operators, block and visual indentation, and range patterns.
