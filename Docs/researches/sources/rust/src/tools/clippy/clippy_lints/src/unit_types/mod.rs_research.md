# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_types/mod.rs

## Purpose
This module declares and coordinates Clippy's unit-type lints: `LET_UNIT_VALUE`, `UNIT_ARG`, and `UNIT_CMP`.

## Important APIs/Data Structures
The main pass is `UnitTypes { format_args: FormatArgsStorage }`. It declares three lints and delegates implementation to `let_unit_value`, `unit_arg`, and `unit_cmp`.

## Control Flow
`check_local` delegates let-statement analysis to `let_unit_value::check`. `check_expr` runs `unit_cmp::check` and then `unit_arg::check` for each expression.

## Dependencies
It depends on `FormatArgsStorage`, rustc HIR `Expr` and `LetStmt`, and sibling helper modules.

## Integration Points
This is the registration point for the combined `UnitTypes` `LateLintPass`. Other Clippy infrastructure supplies the shared format-args cache used by the let-binding helper.

## Risks
Because multiple unit lints run from the same expression hook, ordering matters for diagnostic noise but the helpers target distinct patterns. Shared format-args state must be kept valid across the pass lifetime.

## Test/Build Signals
Tests should verify all three delegated lints fire through the combined pass and do not duplicate each other on common unit-expression patterns. Build risk is low outside pass registration or `FormatArgsStorage` changes.
