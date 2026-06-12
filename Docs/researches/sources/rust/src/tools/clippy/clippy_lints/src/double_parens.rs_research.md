# Research: sources/rust/src/tools/clippy/clippy_lints/src/double_parens.rs

## Purpose
This module implements `DOUBLE_PARENS`, a complexity lint that detects unnecessary double parentheses in expressions and single-argument call sites.

## Important APIs/Data Structures
`DoubleParens` is an `EarlyLintPass`. Helper `check_source` validates that the source text really has redundant nested parentheses and is not a macro repetition pattern.

## Control Flow
`check_expr` handles two shapes: parenthesized expressions whose inner expression is another parenthesized expression or tuple, and function/method calls with a single parenthesized argument. It filters external macros and mismatched syntax contexts, then suggests replacing the redundant span with the inner snippet.

## Dependencies
The pass uses rustc AST expressions, early lint context, Clippy source range/snippet helpers, source text inspection, and diagnostics.

## Integration Points
Because it runs as an early pass, it works before type checking and focuses purely on syntax. It is registered through `declare_lint_pass!` and listed in the central lint registry.

## Risks
Parentheses can be syntactically meaningful in macro repetition, tuples, precedence, and generated code. The source-text guard is critical to avoid deleting required delimiters or linting spans that do not correspond to normal source.

## Test/Build Signals
Tests should cover `((expr))`, `foo((arg))`, method calls, tuples, macro repetition patterns, external macros, comments/spacing around parentheses, and applicability of suggestions.
