# Research: sources/rust/tests/ui/proc-macro/smoke.rs
## Purpose
This file is a proc-macro UI regression test for `smoke`. It expected to compile and run.

## Important APIs/Data Structures
- declares `A`
- declares `main`

## Control Flow
- The file drives behavior through main function, assertions, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate derive_a;`
- attribute `#![allow(unused_must_use)]`
- attribute `#![allow(path_statements)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ proc-macro: derive-a.rs`
- Source size: 20 lines; non-comment Rust tokens are present in this listed file only.
