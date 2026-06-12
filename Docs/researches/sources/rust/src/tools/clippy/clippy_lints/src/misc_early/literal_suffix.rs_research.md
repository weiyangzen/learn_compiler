# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/literal_suffix.rs

## Purpose
Provides suffix-style checks for `SEPARATED_LITERAL_SUFFIX` and `UNSEPARATED_LITERAL_SUFFIX`, enforcing whether numeric type suffixes use an underscore separator.

## Important APIs/Data Structures
The helper `check(cx, lit_span, lit_snip, suffix, sugg_type)` receives the literal source text and parsed suffix from `misc_early/mod.rs`. It emits suggestions through `span_lint_and_then`.

## Control Flow
The function ignores unsuffixed literals. For suffixed literals, it calculates the byte before the suffix. If it is `_`, it warns under `SEPARATED_LITERAL_SUFFIX` and suggests removing the separator; otherwise it warns under `UNSEPARATED_LITERAL_SUFFIX` and suggests adding one.

## Dependencies
Uses `EarlyContext`, `Span`, `Applicability::MachineApplicable`, and lint declarations from the parent module.

## Integration Points
Called by `MiscEarlyLints::check_lit` for integer and suffixed float literals after snippet extraction and token literal parsing.

## Risks
Correctness depends on the snippet being a raw numeric literal and on suffix length arithmetic. The parent filters snippets that do not start with a digit to avoid macro-expanded or built-in macro cases.

## Test/Build Signals
Tests should cover integer and float suffixes with and without underscores, unsuffixed literals, separators in the numeric body, and literals emitted by macros that should be skipped.
