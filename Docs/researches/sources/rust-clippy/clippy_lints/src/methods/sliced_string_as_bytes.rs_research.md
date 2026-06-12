# Research: sources/rust-clippy/clippy_lints/src/methods/sliced_string_as_bytes.rs

## Purpose
Detects slicing a string and then calling `as_bytes`, suggesting slicing the byte view instead.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `is_bounded_range_literal` identifies range literals suitable for safe suggestion construction.

## Control Flow
The check looks for `string_slice.as_bytes()` where the receiver is an index expression over a string. For bounded range literals, it suggests moving `.as_bytes()` before the indexing operation.

## Dependencies
Uses HIR index expressions, type checking for string slices, source snippets, and diagnostics.

## Integration Points
Emits `SLICED_STRING_AS_BYTES`. The method dispatcher supplies candidate `as_bytes` calls.

## Risks
String slicing is UTF-8 boundary checked while byte slicing is not semantically identical for arbitrary indices. The lint restricts to bounded literal ranges to limit risk.

## Test/Build Signals
Tests should include bounded ranges, unbounded ranges, non-literal indices, non-string receivers, and generated suggestion validity.
