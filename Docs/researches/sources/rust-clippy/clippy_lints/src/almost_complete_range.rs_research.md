# Research: sources/rust-clippy/clippy_lints/src/almost_complete_range.rs

## Purpose
This file implements `ALMOST_COMPLETE_RANGE`, a suspicious lint for half-open ASCII ranges like `'a'..'z'` that likely intended an inclusive end.

## Important APIs/data structures
`AlmostCompleteRange` stores an `MsrvStack`. The lint is an `EarlyLintPass` registered via `impl_lint_pass!`. Helper `is_incomplete_range` recognizes byte and char literal ranges for `a-z`, `A-Z`, and `0-9`.

## Control flow
`check_expr` detects expression ranges with `RangeLimits::HalfOpen`; `check_pat` detects pattern ranges with `RangeEnd::Excluded`. Both skip external macros, call `is_incomplete_range`, and suggest inclusive syntax based on MSRV.

## Dependencies
It depends on rustc AST expressions/patterns, source-span helpers, `MsrvStack`, and diagnostic suggestions.

## Integration points
The pass runs before HIR lowering, allowing it to inspect range syntax and suggest `..=` or legacy `...` where appropriate.

## Risks
The detection is intentionally narrow and only handles literal ASCII endpoint pairs. Suggestions are `MaybeIncorrect` because surrounding syntax and MSRV can affect applicability.

## Test/build signals
UI tests should assert diagnostics for expression and pattern ranges, macro exclusions, and MSRV-sensitive suggestions.
