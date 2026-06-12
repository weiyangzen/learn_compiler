# Research: sources/rust/tests/ui/recursion/instantiable.rs
## Purpose
This file is a recursion, recursion-limit, or recursive-type UI test for `instantiable`. It expected to compile and run; contains unsafe/raw-pointer surface. The leading source comment notes: `check that we do not report a type like this as uninstantiable,`.

## Important APIs/Data Structures
- declares `like`
- declares `foo`
- declares `X`
- declares `main`

## Control Flow
- The file drives behavior through main function, raw pointer or unsafe operations, recursive type/function shape.
- Primary callable bodies include: `main`.

## Dependencies
- imports `use std::ptr;`
- attribute `#![allow(non_camel_case_types)]`
- attribute `#![allow(dead_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Recursion-limit and recursive-type tests depend on cycle detection thresholds and overflow reporting.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
