# Research: sources/rust/tests/ui/proc-macro/three-equals.rs
## Purpose
This file is a proc-macro UI regression test for `three equals`. It records compiler behavior for this focused source fixture. The leading source comment notes: `This one is okay.`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate three_equals;`
- imports `use three_equals::three_equals;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: three-equals.rs`
- Inline diagnostic expectation: `three_equals!(==); //~ ERROR found 2 equal signs, need exactly 3`
- Inline diagnostic expectation: `three_equals!(=====); //~ ERROR expected EOF`
- Inline diagnostic expectation: `three_equals!(abc); //~ ERROR expected `=``
- Inline diagnostic expectation: `three_equals!(!!); //~ ERROR expected `=``
- Inline diagnostic expectation: `three_equals!(===a); //~ ERROR expected EOF`
- Source size: 25 lines; non-comment Rust tokens are present in this listed file only.
