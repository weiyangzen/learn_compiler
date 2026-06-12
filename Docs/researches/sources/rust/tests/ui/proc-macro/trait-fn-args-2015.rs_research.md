# Research: sources/rust/tests/ui/proc-macro/trait-fn-args-2015.rs
## Purpose
This file is a proc-macro UI regression test for `trait fn args 2015`. It expected to type-check successfully. The leading source comment notes: `Unnamed arguments in trait functions can be passed through proc macros on 2015 edition.`.

## Important APIs/Data Structures
- declares `functions`
- declares `Tr`
- declares `method`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `method`, `main`.

## Dependencies
- imports `extern crate test_macros;`
- compiletest directive `//@ edition: 2015`
- attribute `#![allow(anonymous_parameters)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Directive signal: `//@ edition: 2015`
- Directive signal: `//@ proc-macro: test-macros.rs`
- Source size: 17 lines; non-comment Rust tokens are present in this listed file only.
