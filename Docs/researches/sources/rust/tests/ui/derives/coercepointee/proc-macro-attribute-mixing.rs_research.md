# Research: sources/rust/tests/ui/derives/coercepointee/proc-macro-attribute-mixing.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `proc-macro-attribute-mixing` in the
`coercepointee` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent:
This test certify that we can mix attribute macros from Rust and external proc-macros. For instance,
`#[derive(Default)]` uses `#[default]` and `#[derive(CoercePointee)]` uses `#[pointee]`. The scoping rule
should allow the use of the said two attributes when external proc-macros

## Important APIs/Data Structures
- feature gates: `derive_coerce_pointee`
- derive attributes: `Default`, `CoercePointee`
- declared items: fn f (line 18), fn g (line 21)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `derive_coerce_pointee`
- imports: `extern crate another_proc_macro`
- compile flags: `//@ compile-flags: -Zunpretty=expanded`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-pass`; `//@ proc-macro: another-proc-macro.rs`; `//@ compile-flags: -Zunpretty=expanded`; `//@ edition: 2015`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 21 lines
