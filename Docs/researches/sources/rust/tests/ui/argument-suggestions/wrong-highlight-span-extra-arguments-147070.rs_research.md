# Research: sources/rust/tests/ui/argument-suggestions/wrong-highlight-span-extra-arguments-147070.rs

## Purpose
This UI test fixture exercises function and method argument diagnostic suggestions in `wrong-highlight-span-extra-arguments-147070.rs`. Its local comment context identifies the scenario as: "The hightlight span should be correct. See #147070".

## Important APIs/Data Structures
Declared items include `new`, `main`, `Thingie`. Important impl targets include `Thingie`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-linux`
- `compile-flags: --error-format=human --color=always`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
the primary risk is weakening coverage by simplifying the fixture without preserving its exact compiletest scenario.

## Test/Build Signals
Compiletest directives: only-linux; compile-flags: --error-format=human --color=always. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.
