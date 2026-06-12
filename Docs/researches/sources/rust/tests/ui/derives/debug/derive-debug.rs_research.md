# Research: sources/rust/tests/ui/derives/debug/derive-debug.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-debug` in the `debug` area. It
verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds, helper
attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: struct Unit (line 4), struct Tuple (line 7), struct Struct (line 10), enum Enum (line 13), struct Pointers (line 20), macro t (line 22), fn main (line 28)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `main`.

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
- source size signal: 35 lines
