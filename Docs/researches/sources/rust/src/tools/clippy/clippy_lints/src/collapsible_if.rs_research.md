# Research: sources/rust/src/tools/clippy/clippy_lints/src/collapsible_if.rs

## Purpose
This file implements `COLLAPSIBLE_ELSE_IF` and `COLLAPSIBLE_IF`, suggesting flatter `else if` chains or combined `if` conditions.

## Important APIs/data structures
`CollapsibleIf` stores MSRV and `lint_commented_code` configuration. Helpers include `check_collapsible_else_if`, `check_collapsible_if_if`, `eligible_condition`, `check_significant_tokens_and_expect_attrs`, `expr_block`, `parens_around`, and `peel_parens`.

## Control flow
`check_expr` inspects non-expanded `if` expressions. For `else { if ... }`, it verifies the else block has only the inner if and no significant comments/cfg-sensitive tokens, then emits multipart suggestions to remove braces and rewrite `if` to `else if`. For nested `if` without `else`, it checks condition eligibility, handles `if let` chains by MSRV, removes the inner block braces, replaces inner `if` with `&&`, and adds parentheses around `||` conditions when needed.

## Dependencies
It depends on rustc HIR blocks and statements, lexer tokenization, source span utilities, Clippy MSRV helpers, comment/cfg detection, lint expectation metadata, and diagnostics.

## Integration points
It is a standalone late expression lint but shares `parens_around` with nearby style logic through `pub(super)` visibility.

## Risks
Source rewriting is delicate because comments, attributes, cfgs, parentheses, and whitespace can change meaning or produce bad formatting. The file contains several token and span guards to avoid unsafe suggestions.

## Test/build signals
Tests should cover else-if collapse, nested-if condition combining, comments, cfg attributes, `#[expect]`, `if let` chains under MSRV, `||` parentheses, one-sided branches, and macro expansions.
