# Research: sources/rust/src/tools/clippy/clippy_lints/src/almost_complete_range.rs

## Purpose
This file implements `ALMOST_COMPLETE_RANGE`, warning on half-open ASCII ranges such as `'a'..'z'` that almost certainly intended to include the final value.

## Important APIs/Data Structures
`AlmostCompleteRange` stores an `MsrvStack`. `is_incomplete_range` recognizes literal byte/char ranges for `a-z`, `A-Z`, and `0-9`. The lint is an early lint pass.

## Control Flow
`check_expr` matches half-open range expressions with literal endpoints and suggests `..=` when the MSRV supports inclusive ranges. `check_pat` handles pattern ranges with `RangeEnd::Excluded`, suggesting `..=` or legacy `...` depending on MSRV. Both callbacks skip external macros and use source-span helpers to target only the range operator.

## Dependencies
It depends on `clippy_config`, `clippy_utils::diagnostics`, `clippy_utils::msrvs`, source-span helpers, rustc AST range/literal types, and rustc early lint APIs.

## Integration Points
It integrates with early lint registration through `impl_lint_pass!` and supports `extract_msrv_attr!` so crate attributes can adjust MSRV.

## Risks
The lint intentionally detects only the common ASCII full-range endpoints. Suggestions are marked maybe incorrect because textual context and editions/MSRV can affect replacement. Macro-generated spans are skipped to avoid bad edits.

## Test/Build Signals
Tests should exercise expression and pattern ranges, byte and char literals, inclusive-range MSRV behavior, external macros, and non-target ranges that must not lint.
