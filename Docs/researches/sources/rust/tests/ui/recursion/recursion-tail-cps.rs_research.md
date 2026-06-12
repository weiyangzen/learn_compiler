# Research: sources/rust/tests/ui/recursion/recursion-tail-cps.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursion tail cps`. It expected to compile and run. The leading source comment notes: `! Verify that mutually recursive functions use CPS to avoid overflowing the stack.`.

## Important APIs/Data Structures
- declares `checktrue`
- declares `main`
- declares `evenk`
- declares `oddk`

## Control Flow
- The file drives behavior through main function, assertions, macro expansion, recursive type/function shape.
- Primary callable bodies include: `checktrue`, `main`, `evenk`, `oddk`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 34 lines; non-comment Rust tokens are present in this listed file only.
