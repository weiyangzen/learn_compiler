# Research: sources/rust/tests/ui/derives/debug/derive-debug-2.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-debug-2` in the `debug` area.
It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds, helper
attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: enum A (line 6), enum B (line 8), enum C (line 10), enum D (line 12), struct E (line 14), struct F (line 16), struct G (line 18), struct H (line 20), struct I (line 22), struct J (line 24), struct Custom (line 26), impl fmt::Debug for Custom (line 27); 6 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `fmt`, `to_show`, `to_show`, `main`.

## Dependencies
- imports: `use std::fmt`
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
- source size signal: 54 lines
