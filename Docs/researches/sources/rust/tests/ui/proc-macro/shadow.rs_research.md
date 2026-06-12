# Research: sources/rust/tests/ui/proc-macro/shadow.rs
## Purpose
This file is a proc-macro UI regression test for `shadow`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate test_macros;`
- imports `extern crate test_macros; //~ ERROR the name `test_macros` is defined multiple times`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: test-macros.rs`
- Inline diagnostic expectation: `extern crate test_macros; //~ ERROR the name `test_macros` is defined multiple times`
- Source size: 8 lines; non-comment Rust tokens are present in this listed file only.
