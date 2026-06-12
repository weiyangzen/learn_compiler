# Research: sources/rust/tests/ui/proc-macro/resolved-located-at.rs
## Purpose
This file is a proc-macro UI regression test for `resolved located at`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate resolved_located_at;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: resolved-located-at.rs`
- Inline diagnostic expectation: `//~^ ERROR expected error`
- Inline diagnostic expectation: `//~| ERROR mismatched types`
- Source size: 10 lines; non-comment Rust tokens are present in this listed file only.
