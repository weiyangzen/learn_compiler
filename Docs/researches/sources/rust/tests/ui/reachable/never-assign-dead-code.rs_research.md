# Research: sources/rust/tests/ui/reachable/never-assign-dead-code.rs
## Purpose
This file is a reachability and unreachable-code UI test for `never assign dead code`. It expected to type-check successfully; depends on unstable feature gates. The leading source comment notes: `Test that an assignment of type ! makes the rest of the block dead code.`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- attribute `#![feature(never_type)]`
- attribute `#![warn(unused)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Inline diagnostic expectation: `let x: ! = panic!("aah"); //~ WARN unused`
- Inline diagnostic expectation: `drop(x); //~ WARN unreachable`
- Inline diagnostic expectation: `//~^ WARN unreachable`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
