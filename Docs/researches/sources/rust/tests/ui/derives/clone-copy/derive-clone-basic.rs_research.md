# Research: sources/rust/tests/ui/derives/clone-copy/derive-clone-basic.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-clone-basic` in the `clone-
copy` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: Make
sure that `derive(Clone)` works for simple structs and enums. Regression test for issue #30244

## Important APIs/Data Structures
- derive attributes: `Clone`, `Copy, Clone`
- declared items: enum SimpleEnum (line 6), enum GenericEnum (line 13), struct TupleStruct (line 20), struct GenericStruct (line 23), struct GenericTupleStruct (line 30), struct ManyPrimitives (line 33), struct Array (line 56), fn main (line 60)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `main`.

## Dependencies
- crate lint/config attrs: `allow(dead_code)`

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
- source size signal: 65 lines
