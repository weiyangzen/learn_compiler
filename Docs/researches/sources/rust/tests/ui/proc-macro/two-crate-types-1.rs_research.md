# Research: sources/rust/tests/ui/proc-macro/two-crate-types-1.rs
## Purpose
This file is a proc-macro UI regression test for `two crate types 1`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `with`

## Control Flow
- The test is mostly declarative; parsing, name resolution, type checking, or linting of the item definitions is the behavior under test.

## Dependencies
- attribute `#![crate_type = "proc-macro"]`
- attribute `#![crate_type = "rlib"]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ force-host`
- Directive signal: `//@ no-prefer-dynamic`
- Inline diagnostic expectation: `//~? ERROR cannot mix `proc-macro` crate type with others`
- Source size: 7 lines; non-comment Rust tokens are present in this listed file only.
