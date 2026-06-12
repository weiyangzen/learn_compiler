# Research: sources/rust/tests/ui/proc-macro/struct-field-macro.rs
## Purpose
This file is a proc-macro UI regression test for `struct field macro`. It expected to compile and run.

## Important APIs/Data Structures
- declares `int`
- declares `S`
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate derive_nothing;`
- attribute `#![allow(dead_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ proc-macro: derive-nothing.rs`
- Source size: 18 lines; non-comment Rust tokens are present in this listed file only.
