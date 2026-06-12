# Research: sources/rust/tests/ui/derives/derive-on-drop-type.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-on-drop-type` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: Regression test
for https://github.com/rust-lang/rust/issues/6341.

## Important APIs/Data Structures
- derive attributes: `PartialEq`
- declared items: struct A (line 5), impl Drop for A (line 9), fn drop (line 10), fn main (line 13)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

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
- source size signal: 13 lines
