# Research: sources/rust/tests/ui/reachable/expr_struct.rs
## Purpose
This file is a reachability and unreachable-code UI test for `expr struct`. It depends on unstable feature gates. The leading source comment notes: `struct expr is unreachable:`.

## Important APIs/Data Structures
- declares `Foo`
- declares `a`
- declares `expr`
- declares `b`
- declares `c`
- declares `d`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `a`, `b`, `c`, `d`, `main`.

## Dependencies
- attribute `#![allow(unused_variables)]`
- attribute `#![allow(unused_assignments)]`
- attribute `#![allow(dead_code)]`
- attribute `#![deny(unreachable_code)]`
- attribute `#![feature(type_ascription)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `let x = Foo { a: 22, b: 33, ..return }; //~ ERROR unreachable`
- Inline diagnostic expectation: `let x = Foo { a: return, b: 33, ..return }; //~ ERROR unreachable`
- Inline diagnostic expectation: `let x = Foo { a: 22, b: return, ..return }; //~ ERROR unreachable`
- Inline diagnostic expectation: `let x = Foo { a: 22, b: return }; //~ ERROR unreachable`
- Source size: 32 lines; non-comment Rust tokens are present in this listed file only.
