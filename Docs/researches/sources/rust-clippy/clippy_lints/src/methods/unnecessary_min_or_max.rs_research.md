# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_min_or_max.rs

## Purpose
Detects `min` or `max` calls where one side is already the known numeric extrema and the result is predetermined.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `detect_extrema` identifies minimum or maximum literal values, and `Extrema` represents the detected bound.

## Control Flow
The check compares call arguments and known type bounds. If `min` or `max` cannot change the value because of the bound, it emits a suggestion replacing the call with the meaningful side.

## Dependencies
Uses constant/literal analysis, type information, ordering, snippets, and `span_lint_and_sugg`.

## Integration Points
Emits `UNNECESSARY_MIN_OR_MAX` for candidate method calls.

## Risks
Numeric suffixes, inferred types, and overflowed literals can affect bound detection. The lint should only fire when the extrema is certain.

## Test/Build Signals
Tests should include signed and unsigned integer types, min/max constants, non-extreme literals, inferred types, and suggestion direction.
