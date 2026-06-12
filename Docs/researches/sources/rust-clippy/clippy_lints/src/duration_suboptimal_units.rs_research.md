# Research: sources/rust-clippy/clippy_lints/src/duration_suboptimal_units.rs

## Purpose
Implements `DURATION_SUBOPTIMAL_UNITS`, recommending larger `Duration::from_*` constructors when an integer value is evenly convertible and clearer.

## Important APIs/Data Structures
`DurationSuboptimalUnits` stores `msrv: Msrv` and ordered `units: Vec<Unit>`. `Unit` records constructor symbol, factor from previous unit, and stable version. `UNITS` covers nanos through hours; `EXTENDED_UNITS` covers days/weeks behind `duration_constructors`.

## Control Flow
`check_expr` matches `Duration::from_*` calls with one `u64` argument, rejects external macros, evaluates only local constants/literals, skips zero, and calls `promote`. `promote` walks larger units in order, requiring exact divisibility and MSRV support. Literal arguments only lint when the promoted value is greater than ten; computed expressions always lint.

## Dependencies
Depends on `ConstEvalCtxt`, Clippy MSRV utilities, diagnostic symbols, rustc type checking, feature flags, and a local `div_exact` helper on integers.

## Integration Points
The pass is config and feature aware. Suggestions are multipart replacements of constructor name and argument.

## Risks
The unit order is semantic; changing it breaks promotion math. Avoiding referenced constants is intentional to preserve named constants.

## Test/Build Signals
Tests should cover millis-to-secs, secs-to-mins/hours, expression arguments, small literal suppression, MSRV gates, feature-gated days/weeks, zero, constants, and macro spans.
