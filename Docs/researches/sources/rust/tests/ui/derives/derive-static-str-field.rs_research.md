# Research: sources/rust/tests/ui/derives/derive-static-str-field.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-static-str-field` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
Regression test for https://github.com/rust-lang/rust/issues/18738.

## Important APIs/Data Structures
- derive attributes: `Eq, PartialEq, PartialOrd, Ord`
- declared items: enum Test (line 5), struct Version (line 11), struct Foo (line 16), fn main (line 18)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- crate lint/config attrs: `allow(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 18 lines
