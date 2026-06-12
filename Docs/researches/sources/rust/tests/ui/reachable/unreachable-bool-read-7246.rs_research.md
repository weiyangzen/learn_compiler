# Research: sources/rust/tests/ui/reachable/unreachable-bool-read-7246.rs
## Purpose
This file is a reachability and unreachable-code UI test for `unreachable bool read 7246`. It contains unsafe/raw-pointer surface. The leading source comment notes: `https://github.com/rust-lang/rust/issues/7246`.

## Important APIs/Data Structures
- declares `g`
- declares `main`

## Control Flow
- The file drives behavior through main function, raw pointer or unsafe operations.
- Primary callable bodies include: `g`, `main`.

## Dependencies
- imports `use std::ptr;`
- attribute `#![deny(unreachable_code)]`
- attribute `#![allow(dead_code)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Reachability warnings depend on diverging-expression analysis and lint placement.

## Test/Build Signals
- Inline diagnostic expectation: `if *ptr::null() {}; //~ ERROR unreachable`
- Inline diagnostic expectation: `//~| ERROR dereferencing a null pointer`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
