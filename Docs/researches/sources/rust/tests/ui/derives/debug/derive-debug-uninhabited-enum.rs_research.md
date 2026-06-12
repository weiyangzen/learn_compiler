# Research: sources/rust/tests/ui/derives/debug/derive-debug-uninhabited-enum.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-debug-uninhabited-enum` in the
`debug` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
Regression test for `#[derive(Debug)]` on enums with uninhabited variants. Ensures there are no special
warnings about uninhabited types when deriving Debug on an enum with uninhabited variants, only standard
unused warnings. Issue: https://github.com/rust-lang/rust/issues/38885

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: enum Void (line 12), enum Foo (line 15), fn main (line 20)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- compile flags: `//@ compile-flags: -Wunused`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`; `//@ compile-flags: -Wunused`
- harness expectation: `check-pass`
- expected diagnostics: 0 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 23 lines
