# Research: sources/rust/tests/ui/derives/deriving-with-helper.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-with-helper` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- feature gates: `decl_macro`, `lang_items`, `no_core`, `rustc_attrs`
- derive attributes: `Default`
- internal rustc attrs: `rustc_builtin_macro`
- declared items: mod default (line 21), trait Default (line 22), fn default (line 23), impl Default for u8 (line 26), fn default (line 27), enum S (line 34)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `decl_macro`, `lang_items`, `no_core`, `rustc_attrs`
- imports: `extern crate minicore`; `use minicore::*`
- compile flags: `//@ compile-flags: --crate-type=lib`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ add-minicore`; `//@ check-pass`; `//@ compile-flags: --crate-type=lib`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 37 lines
