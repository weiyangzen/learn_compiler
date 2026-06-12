# Research: sources/rust/tests/ui/derives/deriving-from-wrong-target.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-from-wrong-target` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- feature gates: `derive_from`
- derive attributes: `From`
- declared items: struct S1 (line 10), struct S2 (line 14), struct S3 (line 18), struct S4 (line 22), enum E1 (line 29), struct SUnsizedField (line 32), fn main (line 37)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `derive_from`
- imports: `use std::from::From`
- crate lint/config attrs: `allow(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ check-fail`
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 37 lines
