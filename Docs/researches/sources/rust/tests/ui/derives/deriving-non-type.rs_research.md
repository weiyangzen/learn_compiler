# Research: sources/rust/tests/ui/derives/deriving-non-type.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-non-type` in the `derive`
area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types, bounds,
helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `PartialEq`
- declared items: struct S (line 3), trait T (line 6), impl S (line 9), impl T for S (line 12), static s (line 15), const c (line 18), mod m (line 21), type A (line 27), fn main (line 30)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 9
diagnostic markers, with 9 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `allow(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 9 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 30 lines
