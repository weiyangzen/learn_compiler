# Research: sources/rust/tests/ui/derives/deriving-with-repr-packed-3.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-with-repr-packed-3` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: check
that derive on a packed struct does not call field methods with a misaligned field.

## Important APIs/Data Structures
- derive attributes: `Copy, Clone`, `Copy, Clone, PartialEq`, `PartialEq`
- declared items: struct Aligned (line 8), fn check_align (line 11), impl PartialEq for Aligned (line 16), fn eq (line 17), struct Packed (line 26), struct Dealigned (line 30), fn main (line 32)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `check_align`, `eq`, `main`.

## Dependencies
- imports: `use std::mem`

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
- source size signal: 36 lines
