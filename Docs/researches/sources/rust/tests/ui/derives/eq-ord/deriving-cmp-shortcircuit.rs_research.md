# Research: sources/rust/tests/ui/derives/eq-ord/deriving-cmp-shortcircuit.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-cmp-shortcircuit` in the
`eq-ord` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: check
that the derived impls for the comparison traits shortcircuit where possible, by having a type that panics
when compared as the second element, so this passes iff the instances shortcircuit.

## Important APIs/Data Structures
- derive attributes: `PartialEq,PartialOrd,Eq,Ord`
- declared items: struct FailCmp (line 9), impl PartialEq for FailCmp (line 10), fn eq (line 11), impl PartialOrd for FailCmp (line 14), fn partial_cmp (line 15), impl Eq for FailCmp (line 18), impl Ord for FailCmp (line 20), fn cmp (line 21), struct ShortCircuit (line 25), fn main (line 30)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `eq`, `partial_cmp`, `cmp`, `main`.

## Dependencies
- imports: `use std::cmp::Ordering`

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
- source size signal: 37 lines
