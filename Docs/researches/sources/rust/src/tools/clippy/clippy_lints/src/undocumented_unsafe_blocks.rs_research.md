# Research: sources/rust/src/tools/clippy/clippy_lints/src/undocumented_unsafe_blocks.rs

## Purpose
This file implements two safety-comment lints: missing `SAFETY:` comments for user-written unsafe blocks/impls, and unnecessary `SAFETY:` comments on safe code. It enforces local documentation discipline around unsafe operations.

## Important APIs/Data Structures
The pass is `UndocumentedUnsafeBlocks { accept_comment_above_statement, accept_comment_above_attributes }`. Important helpers include `block_has_safety_comment`, `item_has_safety_comment`, `stmt_has_safety_comment`, `text_has_safety_comment`, `block_parents_have_safety_comment`, `expr_has_unnecessary_safety_comment`, and enum `HasSafetyComment`.

## Control Flow
`check_block` lints unsafe blocks lacking accepted preceding or inner safety comments, while also checking tail expressions with unnecessary safety comments. `check_stmt` checks statement-level unnecessary comments. `check_item` classifies item-level safety comments, then either validates unsafe impl requirements or reports unnecessary comments on safe impls, consts/statics, unsafe functions, and other items.

## Dependencies
It depends on `clippy_config::Conf`, source-map line lookup, syntax contexts, macro expansion metadata, rustc lexer tokenization for block comments, HIR parent traversal, const RHS extraction, and lint allow checks.

## Integration Points
The pass is registered as a `LateLintPass` for `UNDOCUMENTED_UNSAFE_BLOCKS` and `UNNECESSARY_SAFETY_COMMENT`. It uses Clippy config knobs to decide whether statement-level comments and comments above attributes are accepted.

## Risks
This is source-text sensitive. Macro expansions, missing source text, doc-comment code blocks, attributes between comments and unsafe code, and edition/context spans can all affect correctness. Several helper paths intentionally return `Maybe` and suppress linting when the source relationship is unclear.

## Test/Build Signals
Tests should cover unsafe blocks, unsafe impls, inner comments, comments above statements and attributes, block comments, doc comments, macros, proc-macro generated unsafe, safe items with unnecessary comments, unsafe functions needing `# Safety`, const/static unsafe blocks, and lint allow attributes. Build risk is high around source map, HIR parent, and lexer APIs.
