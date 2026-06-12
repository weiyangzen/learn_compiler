# Research: sources/rust/tests/ui/derives/eq-ord/derive-partial-ord.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-partial-ord` in the `eq-ord`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: Checks that in
a derived implementation of PartialOrd the lt, le, ge, gt methods are consistent with partial_cmp. Also
verifies that implementation is consistent with that for tuples. Check impl for a tuple. Check derived impl.
Check that impls agree with each other.

## Important APIs/Data Structures
- derive attributes: `PartialEq, PartialOrd`
- declared items: struct P (line 7), fn main (line 9), fn check (line 32)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `main`, `check`.

## Dependencies
- imports: `use std::cmp::Ordering::*`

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
- source size signal: 60 lines
