# Research: sources/rust-clippy/clippy_lints/src/formatting.rs

## Purpose

`formatting.rs` is an early lint pass for suspicious source formatting that may hide a typo: missing array commas, missing `else`, misleading assignment spacing, misleading unary-operator spacing, and awkward `else` line breaks.

## Important APIs/Data Structures

The pass is `Formatting`, declared with `declare_lint_pass!`. Its helper functions are `check_assign`, `check_unop`, `check_else`, `check_array`, `check_missing_else`, `has_unary_equivalent`, `indentation`, `is_block`, and `is_if`. It works over rustc AST `Expr`, `Block`, and `StmtKind` rather than typed HIR.

## Control Flow

`check_block` scans adjacent expression statements for an `if` immediately followed by a block or another `if`, indicating a likely missing `else`. `check_expr` dispatches to specific syntax checks: assignment RHS unary expressions with snippets ending in `=`, binary RHS unary spacing such as `&&! x`, malformed `else` spacing, binary expressions inside array elements spanning lines, and suspicious adjacent if/block expressions.

## Dependencies

Dependencies are `clippy_utils` diagnostics, `snippet_opt`, `is_span_if`, early lint context, rustc AST expression kinds, source-map column lookup, and span expansion checks.

## Integration Points

This pass runs before type checking and complements rustfmt by catching code that is syntactically valid but visually misleading. It integrates as a Clippy early lint pass rather than the later typed lint passes used by most files in this group.

## Risks

Because it is syntax- and snippet-driven, it is sensitive to macro spans, comments, line endings, and unusual formatting styles such as Allman braces. It deliberately has guards for expansion spans, external macros, comments in `else` snippets, and span anomalies.

## Test/Build Signals

Test signals should include early UI tests for each lint, comments around `else`, Allman-style allowed cases, arrays with multiline binary expressions, macros/proc macros, Windows line endings, and cases where rustfmt-compatible formatting should remain silent.
