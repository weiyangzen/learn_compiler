# Research: sources/rust/tests/ui/annotate-moves/annotate-moves-size-limit-invalid.rs

## Purpose
This UI test fixture exercises move-path diagnostic annotation and flag validation in `annotate-moves-size-limit-invalid.rs`. Its local comment context identifies the scenario as: "Test that negative size limits are rejected".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: -Z annotate-moves=-5`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: compile-flags: -Z annotate-moves=-5. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.
