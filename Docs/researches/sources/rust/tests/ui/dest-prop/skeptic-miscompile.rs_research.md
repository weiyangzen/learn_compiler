# Research: sources/rust/tests/ui/dest-prop/skeptic-miscompile.rs

## Purpose
This UI test is a destination-propagation optimization regression for `skeptic-miscompile`. It keeps a known
miscompile shape in the UI suite so codegen and MIR optimization behavior continue to preserve observable
semantics.

## Important APIs/Data Structures
- declared items: trait IterExt (line 5), fn fold_ex (line 6), impl IterExt for T (line 19), fn main (line 21)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include
`fold_ex`, `main`.

## Dependencies
- compile flags: `//@ compile-flags: -Zmir-opt-level=3`

## Integration Points
- Integrated as a rustc UI test in the `destination propagation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.

## Test/Build Signals
- directives: `//@ run-pass`; `//@ compile-flags: -Zmir-opt-level=3`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 24 lines
