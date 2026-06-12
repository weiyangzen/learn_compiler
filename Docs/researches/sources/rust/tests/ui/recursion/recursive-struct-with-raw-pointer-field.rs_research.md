# Research: sources/rust/tests/ui/recursion/recursive-struct-with-raw-pointer-field.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `recursive struct with raw pointer field`. It expected to compile and run; contains unsafe/raw-pointer surface. The leading source comment notes: `! Regression test for <https://github.com/rust-lang/rust/issues/19001>`.

## Important APIs/Data Structures
- declares `Loopy`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, raw pointer or unsafe operations, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![allow(dead_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 12 lines; non-comment Rust tokens are present in this listed file only.
