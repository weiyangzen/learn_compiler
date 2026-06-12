# Research: sources/rust/tests/ui/recursion/recursion_limit/min-recursion-limit-attr-wins.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `min recursion limit attr wins`. It expected to type-check successfully. The leading source comment notes: `200`.

## Important APIs/Data Structures
- declares `count`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- compiletest directive `//@ compile-flags: -Z min-recursion-limit=256`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ compile-flags: -Z min-recursion-limit=256`
- Directive signal: `//@ check-pass`
- Source size: 24 lines; non-comment Rust tokens are present in this listed file only.
