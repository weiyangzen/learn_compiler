# Research: sources/rust/src/tools/clippy/clippy_lints/src/formatting.rs

## Purpose
Defines early syntax/formatting lints: `POSSIBLE_MISSING_COMMA`, `POSSIBLE_MISSING_ELSE`, `SUSPICIOUS_ASSIGNMENT_FORMATTING`, `SUSPICIOUS_ELSE_FORMATTING`, and `SUSPICIOUS_UNARY_OP_FORMATTING`.

## Important APIs/Data Structures
`Formatting` is an `EarlyLintPass`. Helper functions inspect AST `Expr`, `Block`, `StmtKind`, span gaps, indentation, and snippets between tokens.

## Control Flow
`check_expr` delegates to assignment, unary-op, else-formatting, and array checks. `check_block` compares adjacent expression statements for missing `else`. The lint logic uses spans between AST nodes to detect token spacing that makes `=-`, `=!`, `&&!`, line-broken `else`, missing `else`, or multiline binary array elements look suspicious.

## Dependencies
Uses rustc AST early lint APIs, `snippet_opt`, `is_span_if`, source map indentation, and diagnostic note/help helpers.

## Integration Points
Runs before type checking and therefore relies entirely on syntax/spans. It complements rustfmt by identifying formatting that changes apparent meaning.

## Risks
Span text can be unreliable for proc macros or comments; the code includes expansion and snippet guards. Style exceptions such as Allman braces are explicitly allowed.

## Test/Build Signals
Tests should cover each lint, comments around `else`, Allman style exceptions, multiline array elements, proc-macro span anomalies, unary/binary operator spacing, and adjacent if/block statements.
