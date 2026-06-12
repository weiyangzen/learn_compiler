# Research: sources/rust/tests/ui/derives/derive-marker-tricky.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derive-marker-tricky` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: Test that
`#[rustc_copy_clone_marker]` is not injected when a user-defined derive shadows a built-in derive in non-
trivial scope (e.g. in a nested module).

## Important APIs/Data Structures
- derive attributes: `Copy`
- internal rustc attrs: `rustc_copy_clone_marker`
- declared items: mod m (line 9), struct S (line 13), fn main (line 16)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- imports: `extern crate derive_marker_tricky`; `use derive_marker_tricky::NoMarker as Copy`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`; `//@ proc-macro: derive-marker-tricky.rs`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 16 lines
