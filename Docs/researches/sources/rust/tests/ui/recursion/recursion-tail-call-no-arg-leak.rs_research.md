# Research: sources/rust/tests/ui/recursion/recursion-tail-call-no-arg-leak.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursion tail call no arg leak`. It expected to compile and run. The leading source comment notes: `! This test verifies that tail call optimization does not lead to argument slot leaks.`.

## Important APIs/Data Structures
- declares `inner`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, recursive type/function shape.
- Primary callable bodies include: `inner`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 15 lines; non-comment Rust tokens are present in this listed file only.
