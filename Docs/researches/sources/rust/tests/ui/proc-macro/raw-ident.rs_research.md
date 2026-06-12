# Research: sources/rust/tests/ui/proc-macro/raw-ident.rs
## Purpose
This file is a proc-macro UI regression test for `raw ident`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: raw-ident.rs`
- Inline diagnostic expectation: `make_bad_struct!(S); //~ ERROR expected one of`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
