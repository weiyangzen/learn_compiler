# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_clamp.rs

## Purpose
This file implements `MANUAL_CLAMP`, detecting several clamp-like patterns and suggesting the standard `.clamp(min, max)` method.

## Important APIs/Data Structures
`ManualClamp` stores MSRV configuration. `ClampSuggestion` packages the input/min/max expressions, target span, optional assignment target, and optional HIR id for lint-level handling. `InputMinMax`, `TypeClampability`, `BinaryOp`, and `MaybeBorrowedStmtKind` support pattern normalization.

## Control Flow
Expression checking tries patterns in order: `if/else if/else`, chained `.max().min()` or `.min().max()`, free/associated `min(max(...))` calls, `match` guards, and assignment-style `if/else if`. Block checking scans adjacent statement pairs for two independent assignment `if`s. All candidates flow through `is_clamp_meta_pattern`, which normalizes comparison direction, rejects side-effectful expressions, requires `Ord` or float types, and identifies shared input plus unique min/max bounds. `maybe_emit_suggestion` then requires compile-time evidence that min is not greater than max and emits `.clamp(min, max)`, with float-specific NaN/panic notes.

## Dependencies
It depends on constant evaluation, `Ord` trait checks, MSRV `CLAMP`, HIR pattern/statement matching, `eq_expr_value`, side-effect checks, diagnostic-item resolution for min/max functions, `itertools::tuple_windows`, and snippet suggestions.

## Integration Points
Standalone late lint pass with both `check_expr` and `check_block`. It is configured by `Conf::msrv`.

## Risks
Clamp semantics can differ for NaN and panic behavior, so applicability is `MaybeIncorrect`. The file only lints when min/max ordering can be established at compile time. Pattern normalization is broad but still syntactic, so false negatives are expected for more complex value flow.

## Test/Build Signals
Tests should cover all recognized patterns, assignment and expression forms, floats with NaN notes, `Ord` types, compile-time min/max ordering rejection, side-effect rejection, const contexts, MSRV gating, and lint-level attributes on two-if patterns.
