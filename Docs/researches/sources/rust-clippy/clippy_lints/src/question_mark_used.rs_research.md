# Research: sources/rust-clippy/clippy_lints/src/question_mark_used.rs

## Purpose
This file implements the `QUESTION_MARK_USED` restriction lint. It reports uses of the `?` operator for codebases that prefer explicit matches or custom error-propagation macros.

## Important APIs/Data Structures
The lint pass is `QuestionMarkUsed`. It detects `ExprKind::Match(_, _, MatchSource::TryDesugar(_))`, which is rustc HIR's lowered representation of the `?` operator. It uses `span_is_local` to ignore generated or non-local spans.

## Control Flow
`check_expr` runs on every expression. When an expression is a try-desugared match and its span is local, the pass emits `QUESTION_MARK_USED` with a help message suggesting a custom macro or match expression.

## Dependencies
The file depends on `clippy_utils::diagnostics::span_lint_and_then`, `clippy_utils::macros::span_is_local`, rustc HIR expression kinds, `MatchSource`, and the late lint infrastructure.

## Integration Points
`question_mark.rs` imports `QUESTION_MARK_USED` and checks whether that lint is allowed before suggesting new `?` uses. This prevents Clippy from both discouraging `?` and recommending it in the same lint context.

## Risks
The detection relies on rustc preserving `?` as `TryDesugar` in HIR. Macro-origin filtering is important because reporting generated `?` operators would be noisy or unactionable.

## Test/Build Signals
Tests should include direct `?`, macro-generated `?`, allowed/denied lint levels, and interaction with `QUESTION_MARK`. Build signals are mostly rustc HIR enum or match-source API changes.
