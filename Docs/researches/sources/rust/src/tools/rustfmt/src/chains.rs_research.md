# Research: sources/rust/src/tools/rustfmt/src/chains.rs

## Purpose
This module formats chained expressions such as method calls, field access, tuple fields, `.await`, `.use`, `.yield`, and postfix `?` sequences.

## Important APIs/Data Structures
The public entry is `rewrite_chain`. Internal structures include `SubExpr`, `ChainItem`, `ChainItemKind`, `Chain`, `ChainFormatter`, `ChainFormatterShared`, `ChainFormatterBlock`, and `ChainFormatterVisual`. Comment handling is modeled with `CommentPosition` and comment pseudo-items.

## Control Flow
`Chain::from_ast` walks backward through nested chain AST nodes, optionally converts `try!` macros to `?`, groups postfix tries, and injects pre/post comments. Formatting first rewrites the parent/root, then computes child shape based on block or visual indent, formats children, gives special overflow treatment to the last child, joins rewrites with either no connector or newline indentation, and enforces max width.

## Dependencies
It depends on rustc AST/span types, expression/call rewriting, macro try conversion, comment rewriting, list pre-comment extraction, shape utilities, Unicode width helpers, config options, and tracing.

## Integration Points
Expression formatting calls this module when it detects chainable AST forms. It cooperates with closure formatting because the last method call may contain a multi-line closure argument.

## Risks
Span precision is critical for comments and converted `try!` macros. Block versus visual indentation has separate paths, and last-child overflow heuristics can produce regressions in readability or width handling.

## Test/Build Signals
Rustfmt target tests for method chains, comments in chains, tuple fields, try shorthand, async postfixes, style editions, and max-width behavior are the primary validation signals.
