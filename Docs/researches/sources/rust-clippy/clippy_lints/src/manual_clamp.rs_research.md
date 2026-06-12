# Research: sources/rust-clippy/clippy_lints/src/manual_clamp.rs

## Purpose
Implements `MANUAL_CLAMP`, detecting clamp-like min/max patterns and suggesting `.clamp(min, max)`.

## Important APIs/Data Structures
`ManualClamp` stores MSRV. `ClampSuggestion` carries input/min/max, target span, optional assignment target, and optional HIR id for attribute-aware diagnostics. `InputMinMax`, `TypeClampability`, `BinaryOp`, and `MaybeBorrowedStmtKind` support shared pattern normalization.

## Control Flow
`check_expr` ignores expansions and const contexts, then tries patterns for if/else chains, method min/max chains, free min/max calls, match guards, and assignment if/else chains. `check_block` detects adjacent two-if assignment patterns. All paths normalize through `is_clamp_meta_pattern`, which checks ordering operators, side-effect-free operands, shared input, and clampable float or `Ord` types. `maybe_emit_suggestion` validates `min <= max` by const evaluation, emits `.clamp`, and adds float/panic notes.

## Dependencies
Heavy dependencies include HIR matching, constant evaluation, trait implementation checks for `Ord`, `Sugg`, `itertools::tuple_windows`, MSRV `CLAMP`, and Clippy expression equality.

## Integration Points
Standalone late lint using both expression and block callbacks. It integrates with diagnostic-item recognition for `Ord`, `cmp::min/max`, primitive float paths, and lint attributes through optional HIR ids.

## Risks
Suggestions are `MaybeIncorrect` because `clamp` panics on invalid bounds and handles NaN differently. Const-evaluated bound ordering avoids many unsafe rewrites but misses dynamic valid cases.

## Test/Build Signals
Tests should cover every recognized pattern form, float notes, side-effect rejection, const bound ordering, assignment rewrites, MSRV gating, and const-context suppression.
