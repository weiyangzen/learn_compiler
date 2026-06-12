# Research: sources/rust/tests/ui/annotate-moves/annotate-moves-basic.rs

## Purpose
This UI test fixture exercises move-path diagnostic annotation and flag validation in `annotate-moves-basic.rs`. Its local comment context identifies the scenario as: "Test that valid annotate-moves flags are accepted".

## Important APIs/Data Structures
Declared items include `main`, `TestStruct`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: -Z annotate-moves=100`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
the primary risk is weakening coverage by simplifying the fixture without preserving its exact compiletest scenario.

## Test/Build Signals
Compiletest directives: check-pass; compile-flags: -Z annotate-moves=100. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
