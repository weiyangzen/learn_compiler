# Research: sources/rust/tests/ui/derives/six-hundred-fields.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `six-hundred-fields` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: Regression test
for https://github.com/rust-lang/rust/issues/58319.

## Important APIs/Data Structures
- derive attributes: `Clone`
- declared items: fn main (line 3), struct Little (line 5), struct Big (line 8)

## Control Flow
The UI harness expects this source to build pass without running a binary. Compilation success proves that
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
- directives: `//@ build-pass`
- harness expectation: `build-pass`
- expected diagnostics: none inline in this source
- source size signal: 623 lines
