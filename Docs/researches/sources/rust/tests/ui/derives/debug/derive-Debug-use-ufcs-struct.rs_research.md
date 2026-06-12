# Research: sources/rust/tests/ui/derives/debug/derive-Debug-use-ufcs-struct.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-Debug-use-ufcs-struct` in the
`debug` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: struct Bar (line 5), impl Access for T (line 7), trait Access (line 8), fn field (line 9), fn finish (line 13), fn debug_struct (line 17), impl MutAccess for T (line 22), trait MutAccess (line 23), fn field (line 24), fn finish (line 28), fn debug_struct (line 32), fn main (line 37)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `field`, `finish`, `debug_struct`, `field`, `finish`,
`debug_struct`, `main`.

## Dependencies
- crate lint/config attrs: `allow(warnings)`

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
- source size signal: 40 lines
