# Research: sources/rust/src/tools/clippy/clippy_lints/src/duration_suboptimal_units.rs

## Purpose
This module implements `DURATION_SUBOPTIMAL_UNITS`, a pedantic lint that suggests larger `std::time::Duration` constructors when an integer argument is evenly divisible by larger units.

## Important APIs/Data Structures
`DurationSuboptimalUnits` stores configured `Msrv` and an ordered `Vec<Unit>`. `Unit` records constructor symbol, conversion factor from the previous unit, and optional stabilization version. `UNITS` covers nanos through hours; `EXTENDED_UNITS` covers days and weeks behind the `duration_constructors` feature.

## Control Flow
`check_expr` matches `Duration::from_*` calls with one `u64` argument, evaluates only local constants/literals, skips zero, and calls `promote`. `promote` walks larger units in order, stopping when divisibility fails or MSRV does not support the next constructor, and returns the best larger constructor/value pair. The diagnostic replaces both constructor name and argument.

## Dependencies
The lint depends on Clippy configuration/MSRV, rustc feature flags, HIR call matching, diagnostic item detection for `Duration`, constant evaluation via `ConstEvalCtxt`, exact integer division, and diagnostics.

## Integration Points
It integrates with Rust version awareness so suggestions do not use constructors unavailable for the configured MSRV. It also respects feature-gated extended constructors when the current compiler features allow them.

## Risks
The lint intentionally does not evaluate referenced constants to avoid replacing named domain constants with literals. Ordered unit conversion is important; skipping an unavailable intermediate unit would produce wrong promoted values.

## Test/Build Signals
Tests should cover millis-to-secs, secs-to-mins/hours, zero values, indivisible values, local literal/constant evaluation, referenced constants that should not lint, MSRV gates, and feature-gated days/weeks.
