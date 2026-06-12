# Research: sources/rust-clippy/clippy_lints/src/double_parens.rs

## Purpose
Implements `DOUBLE_PARENS`, an early lint for redundant nested parentheses around expressions and single call arguments.

## Important APIs/Data Structures
The pass uses AST `ExprKind::Paren`, `ExprKind::Call`, and `ExprKind::MethodCall`. Suggestions are built with `snippet_with_applicability`, `snippet_with_context`, and `Applicability::MachineApplicable`.

## Control Flow
`check_expr` detects `((...))` or one-argument calls like `foo((x))`. It requires equal syntax context, rejects external macro spans, and calls `check_source` to verify that source text actually contains the redundant outer parentheses. It then suggests replacing the larger span with the inner snippet.

## Dependencies
Depends on early AST lint APIs, source range access through `SpanRangeExt`, and rustc source-map helpers.

## Integration Points
This runs before type checking and relies entirely on syntactic/source evidence. It is independent from semantic Clippy passes.

## Risks
The source check is deliberately conservative to avoid macro repetition patterns such as `$($result),*`. Changes in parser spans could suppress suggestions or accidentally lint necessary syntax.

## Test/Build Signals
Tests should include nested parens, tuple parens, single function and method arguments, macro-generated code, macro repetition patterns, and source formatting with whitespace.
