# Research: sources/rust/tests/ui/proc-macro/two-crate-types-2.rs
## Purpose
This file is a proc-macro UI regression test for `two crate types 2`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `rlib`
- declares `proc`
- declares `with`

## Control Flow
- The test is mostly declarative; parsing, name resolution, type checking, or linting of the item definitions is the behavior under test.

## Dependencies
- compiletest directive `//@ compile-flags: --crate-type rlib --crate-type proc-macro`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ compile-flags: --crate-type rlib --crate-type proc-macro`
- Directive signal: `//@ force-host`
- Inline diagnostic expectation: `//~? ERROR cannot mix `proc-macro` crate type with others`
- Source size: 4 lines; non-comment Rust tokens are present in this listed file only.
