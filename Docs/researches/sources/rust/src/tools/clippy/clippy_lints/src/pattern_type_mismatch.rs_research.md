# Research: sources/rust/src/tools/clippy/clippy_lints/src/pattern_type_mismatch.rs

## Purpose

Warns when a pattern relies on match ergonomics/reference adjustments rather than explicitly matching the reference type.

## Important APIs/Data Structures

`PatternTypeMismatch` is a late lint pass. `DerefPossible` and `Level` classify whether the diagnostic can suggest dereferencing the matched expression and whether the mismatch is top-level. `find_first_mismatch` inspects pattern adjustments.

## Control Flow

The pass checks let statements, match arms, let-expressions, and function parameters. It skips external macro patterns, finds the first pattern whose type-check adjustments include a reference, and emits help suggesting explicit `&_` or `&mut _` patterns and, when possible at top level, dereferencing the scrutinee.

## Dependencies

Depends on HIR patterns/statements/matches, pattern adjustment data from type checking, macro span checks, and diagnostics.

## Integration Points

Standalone late pass. It integrates with rustc match ergonomics data rather than re-deriving adjustments syntactically.

## Risks

The lint is intentionally stylistic/restrictive and can be noisy. It reports only the first mismatch in a pattern to avoid cascaded diagnostics.

## Test/Build Signals

Signals include UI tests for let, match, if-let/let expressions, function parameters, nested patterns, `&mut`, or-patterns, and external macro suppression.
