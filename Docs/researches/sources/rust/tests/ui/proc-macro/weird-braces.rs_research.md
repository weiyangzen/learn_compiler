# Research: sources/rust/tests/ui/proc-macro/weird-braces.rs
## Purpose
This file is a proc-macro UI regression test for `weird braces`. It expected to type-check successfully; depends on unstable feature gates.

## Important APIs/Data Structures
- declares `Foo`
- declares `Bar`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, lifetime/region constraints.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate std;`
- imports `extern crate test_macros;`
- imports `use test_macros::{print_target_and_args};`
- compiletest directive `//@ compile-flags: -Z span-debug`
- attribute `#![feature(custom_inner_attributes)]`
- attribute `#![no_std] // Don't load unnecessary hygiene information from std`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ proc-macro: test-macros.rs`
- Directive signal: `//@ check-pass`
- Directive signal: `//@ compile-flags: -Z span-debug`
- Source size: 23 lines; non-comment Rust tokens are present in this listed file only.
