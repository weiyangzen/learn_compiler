# Research: sources/rust-clippy/clippy_lints/src/undocumented_unsafe_blocks.rs

## Purpose
Defines `UNDOCUMENTED_UNSAFE_BLOCKS` and `UNNECESSARY_SAFETY_COMMENT`, enforcing safety-comment placement around unsafe blocks/impls and rejecting safety comments on safe code.

## Important APIs/Data Structures
`UndocumentedUnsafeBlocks` stores comment-placement config. Major helpers scan block parents, item/statement comments, macro expansions, text tokens, attributes, and inner block comments.

## Control Flow
Late pass hooks check unsafe blocks, statements, and items. Missing-comment paths verify macro/proc-macro exclusions and parent statement comments; unnecessary-comment paths detect `SAFETY:` comments attached to safe expressions/items and emit removal or `# Safety` guidance.

## Dependencies
Uses HIR blocks/items/statements, source-map spans, lexer tokenization, Clippy visitors, lint-allow checks, const RHS conversion, and config flags.

## Integration Points
Registered as a two-lint `LateLintPass` and depends heavily on source text rather than only HIR semantics.

## Risks
Comment detection is span- and formatting-sensitive, especially around macros, attributes, doc comments, and statement-vs-block placement. Config flags change accepted locations.

## Test/Build Signals
Tests should cover unsafe blocks, unsafe impls, const/static unsafe blocks, safe code with `SAFETY:`, doc comments on unsafe fns, attributes between comment and code, macro expansion, proc macros, and configured comment placement.
