# Research: sources/rust-clippy/clippy_lints/src/operators/absurd_extreme_comparisons.rs

## Purpose
Implements the operator-submodule check for comparisons against primitive minimum or maximum values that are always true, always false, or equivalent to equality.

## Important APIs/Data Structures
`check` is exported to the operators lint module and emits `ABSURD_EXTREME_COMPARISONS`. `ExtremeExpr` identifies the culprit expression and whether it is a minimum or maximum. `AbsurdComparisonResult` classifies the conclusion.

## Control Flow
`detect_absurd_comparison` first requires both sides to have the same type and skips casts between fixed-size and target-size integer families. It normalizes comparisons via `normalize_comparison`, const-evaluates both sides for extreme primitive values, and maps `<`/`<=` cases to always-true, always-false, or inequality-impossible results. `check` formats the user-facing help.

## Dependencies
Uses Clippy comparison normalization, const evaluation, integer bit helpers, source snippets, HIR binary operators, and rustc primitive type metadata.

## Integration Points
Called from the parent `operators` lint pass when binary comparison expressions are encountered.

## Risks
Target-sized casts are skipped because cross-target values can change. Only const-evaluable primitive extremes are recognized.

## Test/Build Signals
Tests should cover bool, signed/unsigned integer minima/maxima, `<`/`<=`/mirrored forms, target-sized casts, non-constant operands, and equality suggestions.
