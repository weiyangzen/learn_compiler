# Research: sources/rust/tests/ui/derives/eq-ord/derive-partial-ord-discriminant-64bit.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-partial-ord-
discriminant-64bit` in the `eq-ord` area. It verifies generated impls, diagnostics, hygiene, repr/packed
interactions, associated types, bounds, helper attributes, or runtime correctness of derived methods. Source
comments add this intent: Regression test for https://github.com/rust-lang/rust/issues/15523 Issue 15523:
derive(PartialOrd) should use the provided discriminant values for the derived ordering. This test is checking
corner cases that arise when you have 64-bit values in the variants.

## Important APIs/Data Structures
- derive attributes: `PartialEq, PartialOrd`
- declared items: enum Eu64 (line 12), enum Ei64 (line 20), fn main (line 28)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `main`.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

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
