# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_map_or.rs

## Purpose
Detects boolean `map_or` patterns on `Option` and `Result` that can use direct comparisons or `is_some_and`/`is_ok_and`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `Variant` distinguishes `Option::Some` and `Result::Ok` and provides method names for `is_some_and` or `is_ok_and`.

## Control Flow
The check requires a boolean default and an `Option` or `Result` receiver. It first detects comparison closures like `map_or(false, |x| x == y)` and suggests comparing the receiver to `Some(y)` or `Ok(y)`. Otherwise, it uses MSRV and eager-evaluation checks to suggest `is_some_and` or `is_ok_and` forms when available.

## Dependencies
Uses HIR closure/binary-expression analysis, trait implementation checks, copy checks, parent-expression context, MSRV, suggestions via `Sugg`, and diagnostics.

## Integration Points
Emits `UNNECESSARY_MAP_OR` for candidate `map_or` calls.

## Risks
Comparison rewrites depend on `PartialEq`, copy-ness, and parent precedence. `is_*_and` availability is MSRV-gated.

## Test/Build Signals
Tests should include equality and inequality closures, swapped operands, parenthesized contexts, non-copy compared values, MSRV gates, and non-boolean defaults.
