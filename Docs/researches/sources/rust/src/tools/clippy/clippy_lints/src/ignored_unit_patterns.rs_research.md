# Research: sources/rust/src/tools/clippy/clippy_lints/src/ignored_unit_patterns.rs

## Purpose
This file implements `IGNORED_UNIT_PATTERNS`, suggesting `()` instead of `_` in patterns whose type is unit.

## Important APIs/Data Structures
`IgnoredUnitPatterns` is a `LateLintPass` with a `check_pat` hook. It uses `PatKind::Wild`, pattern type lookup, and HIR parent inspection to decide whether a wildcard unit pattern should be linted.

## Control Flow
For each wildcard pattern, the pass skips macro-expanded spans and checks whether the pattern type, after peeling references, is unit. It suppresses function parameters and `let` bindings with explicit types. Remaining wildcard unit patterns receive a machine-applicable suggestion replacing `_` with `()`.

## Dependencies
The implementation depends on rustc HIR pattern/type APIs, parent node lookup, and Clippy diagnostics.

## Integration Points
This standalone late pass runs on all patterns and lets rustc type checking determine where `_` is known to be unit.

## Risks
The suppression rules intentionally leave some `_` uses alone for readability or explicit typing. Reference peeling means patterns over references to unit can be reported, which should match the lint's explicitness goal.

## Test/Build Signals
Tests should cover match arms, `if let`, `let` without explicit type, `let _: ()`, function parameters, references to unit, macros, and non-unit wildcard patterns.
