# Research: sources/rust/tests/ui/range/exclusive-range-patterns-2021.rs
## Purpose
This file is a range syntax, pattern, or trait UI test for `exclusive range patterns 2021`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions.
- Primary callable bodies include: `main`.

## Dependencies
- compiletest directive `//@ edition:2021`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Range parsing, pattern exhaustiveness, and trait-resolution suggestions are tightly coupled to parser precedence and diagnostics.

## Test/Build Signals
- Directive signal: `//@ edition:2021`
- Inline diagnostic expectation: `//~^ ERROR `...` range patterns are deprecated`
- Source size: 14 lines; non-comment Rust tokens are present in this listed file only.
