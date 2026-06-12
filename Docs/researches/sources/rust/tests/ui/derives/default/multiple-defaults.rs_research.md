# Research: sources/rust/tests/ui/derives/default/multiple-defaults.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `multiple-defaults` in the `default`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods. Source comments add this intent: When we get
multiple `#[default]` variants, we emit several tool-only suggestions to remove all except one of the
`#[default]`s. Originally, we took each defaulted variant and emitted the suggestion for every variant with a
different identifier, causing an ICE when multiple variants have the same identifier:

## Important APIs/Data Structures
- derive attributes: `Default`
- declared items: enum A (line 7), enum E (line 19), macro m (line 29), enum F (line 32)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 8
diagnostic markers, with 4 errors, 0 warnings, 4 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- compile flags: `//@ compile-flags: --crate-type=lib`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ compile-flags: --crate-type=lib`
- harness expectation: `compile-fail`
- expected diagnostics: 4 error markers, 0 warning markers, 4 help markers, 0 note markers
- source size signal: 41 lines
