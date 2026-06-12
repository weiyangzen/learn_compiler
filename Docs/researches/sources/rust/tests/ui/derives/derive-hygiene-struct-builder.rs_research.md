# Research: sources/rust/tests/ui/derives/derive-hygiene-struct-builder.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-hygiene-struct-builder` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
regression test for <https://github.com/rust-lang/rust/issues/42453> struct named "builder" conflicted with
derive macro internals.

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: struct builder (line 8), fn main (line 10)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `main`.

## Dependencies
- crate lint/config attrs: `allow(dead_code)`, `allow(non_camel_case_types)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 10 lines
