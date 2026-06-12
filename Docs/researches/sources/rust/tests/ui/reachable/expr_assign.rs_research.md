# Research: sources/rust/tests/ui/reachable/expr_assign.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr assign`. It contains unsafe/raw-pointer surface; depends on unstable feature gates. The leading source comment notes: `No error here.`.

## Important APIs/Data Structures
- declares `foo`
- declares `bar`
- declares `baz`
- declares `main`

## Control Flow
- The file drives behavior through main function, raw pointer or unsafe operations.
- Primary callable bodies include: `foo`, `bar`, `baz`, `main`.

## Dependencies
- imports `use std::ptr;`
- attribute `#![feature(never_type)]`
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `x = return; //~ ERROR unreachable`
- Inline diagnostic expectation: `*p = return; //~ ERROR unreachable`
- Inline diagnostic expectation: `*{return; &mut i} = 22; //~ ERROR unreachable`
- Source size: 29 lines; non-comment Rust tokens are present in this listed file only.
