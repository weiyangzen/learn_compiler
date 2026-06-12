# Research: sources/rust/tests/ui/proc-macro/subspan.rs
## Purpose
This file is a proc-macro UI regression test for `subspan`. It records compiler behavior for this focused source fixture. The leading source comment notes: `This one emits no error.`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate subspan;`
- imports `use subspan::subspan;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: subspan.rs`
- Inline diagnostic expectation: `subspan!("hi"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("hihi"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("hihihi"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("why I hide? hi!"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("hey, hi, hidy, hidy, hi hi"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("this is a hi, and this is another hi"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("how are you this evening"); //~ ERROR found 'hi's`
- Inline diagnostic expectation: `subspan!("this is highly eradic"); //~ ERROR found 'hi's`
- Source size: 26 lines; non-comment Rust tokens are present in this listed file only.
