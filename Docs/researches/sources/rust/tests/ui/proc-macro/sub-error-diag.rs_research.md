# Research: sources/rust/tests/ui/proc-macro/sub-error-diag.rs
## Purpose
This file is a proc-macro UI regression test for `sub error diag`. It records compiler behavior for this focused source fixture. The leading source comment notes: `Regression test for issue https://github.com/rust-lang/rust/issues/145305, which used to cause an ICE`.

## Important APIs/Data Structures
- declares `foo`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration.
- Primary callable bodies include: `foo`, `main`.

## Dependencies
- imports `extern crate sub_error_diag;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: sub-error-diag.rs`
- Inline diagnostic expectation: `//~? ERROR: Parent message`
- Inline diagnostic expectation: `//~^ ERROR: Child message`
- Source size: 13 lines; non-comment Rust tokens are present in this listed file only.
