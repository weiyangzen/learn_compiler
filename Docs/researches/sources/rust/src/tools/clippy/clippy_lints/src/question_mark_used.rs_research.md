# Research: sources/rust/src/tools/clippy/clippy_lints/src/question_mark_used.rs

## Purpose
Implements the `QUESTION_MARK_USED` restriction lint, which reports direct use of the `?` operator. It supports codebases that require custom error propagation macros or explicit matches instead of `?`.

## Important APIs/Data Structures
The pass is `QuestionMarkUsed`. It looks for `ExprKind::Match(_, _, MatchSource::TryDesugar(_))`, which is rustc HIR's desugared representation of `?`.

## Control Flow
`check_expr` matches try-desugar expressions, skips non-local macro spans with `span_is_local`, and emits a diagnostic with a help message suggesting a custom macro or match expression.

## Dependencies
Uses `clippy_utils::diagnostics::span_lint_and_then`, `clippy_utils::macros::span_is_local`, and rustc HIR match-source classification.

## Integration Points
This lint is also consulted by `question_mark.rs`, which avoids suggesting `?` where `QUESTION_MARK_USED` is not allowed. It is a standalone restriction lint registered through `declare_lint_pass`.

## Risks
The lint depends on `?` continuing to lower to `MatchSource::TryDesugar`. Macro span filtering is important to avoid reporting generated code.

## Test/Build Signals
Tests should exercise ordinary `?`, macro-generated `?`, lint allow/deny interaction with `question_mark`, and future rustc HIR changes to try desugaring.
