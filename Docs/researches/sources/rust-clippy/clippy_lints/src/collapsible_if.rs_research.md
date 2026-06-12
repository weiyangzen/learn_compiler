# Research: sources/rust-clippy/clippy_lints/src/collapsible_if.rs

## Purpose
This file implements `COLLAPSIBLE_ELSE_IF` and `COLLAPSIBLE_IF`. It identifies nested `else { if ... }` blocks that can become `else if`, and nested `if` statements that can be combined with `&&`.

## Important APIs and Data Structures
- `CollapsibleIf { msrv, lint_commented_code }` stores configuration.
- `check_collapsible_else_if` emits `else if` suggestions.
- `check_collapsible_if_if` emits `&&`-combined condition suggestions.
- `eligible_condition` gates `let` conditions on if-let-chain MSRV support.
- `check_significant_tokens_and_expect_attrs` avoids rewriting blocks with meaningful comments, tokens, or unrelated attributes.
- Helper functions include `single_inner_if_else`, `expr_block`, `parens_around`, `span_extract_keyword`, and `peel_parens`.

## Control Flow
`check_expr` handles non-expanded `if` expressions. If an `else` branch is a block containing an inner `if`, and both branches are not symmetric single `if/else` blocks, it tries the `else if` lint. If there is no else branch, the condition is eligible, and the then block contains a single inner `if` without an else, it tries the `&&` lint. Suggestions are multipart so braces, parentheses, keywords, and condition parentheses can be edited independently.

## Dependencies
The file uses Clippy diagnostics, MSRV helpers, source/token utilities, cfg-span detection, snippets, and symbols. Rustc dependencies include HIR blocks and expressions, AST binary operator kinds, meta attributes, lexer token kinds, lint levels, and source spans.

## Integration Points
The pass is registered with `impl_lint_pass!` for two lints. It integrates with `#[expect(clippy::collapsible_if)]` and `#[expect(clippy::collapsible_else_if)]` handling so expected lints are still fulfilled when the attribute is the only significant token.

## Risks
Textual rewrites are sensitive to comments, cfg attributes, macro spans, parentheses, whitespace between `else` and `if`, and `||` precedence. If-let chains are MSRV-sensitive. The implementation must avoid producing less readable output for mirrored nested `if/else` branches.

## Test and Build Signals
Tests should cover commented blocks, attributes and expect attributes, cfg between braces and inner if, let chains below and above MSRV, `||` conditions requiring parentheses, parenthesized inner ifs, semicolon statements, and symmetric branch suppression. Build signals include rustc HIR and lexer API changes.
