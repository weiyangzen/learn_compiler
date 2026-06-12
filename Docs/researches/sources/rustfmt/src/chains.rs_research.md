# Research: sources/rustfmt/src/chains.rs

## Purpose
Formats chained expressions such as field access, method calls, postfix `?`, `.await`, `.use`, and `.yield`.

## Important APIs/data structures
Main public-in-crate API is `rewrite_chain`. Internal structures include `SubExpr`, `ChainItem`, `ChainItemKind`, `Chain`, `ChainFormatterShared`, `ChainFormatterBlock`, and `ChainFormatterVisual`.

## Control flow
`rewrite_chain` builds a `Chain` from an AST expression. `Chain::from_ast` walks nested chain expressions from outermost to parent, converts try macros when configured, attaches comments as synthetic chain items, then delegates formatting. Formatting chooses block or visual strategy, formats a root to avoid orphaning, computes child shape, formats children and the special last child, then joins with either empty connectors or newlines.

## Dependencies
Depends on rustc AST/span types, `thin_vec`, tracing, and rustfmt modules for comments, config, expression calls, macro try conversion, rewrite errors, shape calculation, source snippets, and string width utilities.

## Integration points
Called by expression formatting when a chain-like AST is encountered. It integrates with config options such as `chain_indent`, `chain_width`, `use_try_shorthand`, `force_one_line_chain`, indent style, and style edition.

## Risks
This code is span- and comment-sensitive; incorrect spans can drop or misplace comments around `?` and dots. The read source contains duplicated span assignment and an extra closing brace around `ChainFormatterBlock`, which are suspicious build hazards. Last-child overflow heuristics are complex and may produce unstable formatting around multiline closures.

## Test/build signals
No tests are in this file. Formatting regression tests for chained expressions elsewhere are the main signal; build success also catches structural issues in formatter trait implementations.
