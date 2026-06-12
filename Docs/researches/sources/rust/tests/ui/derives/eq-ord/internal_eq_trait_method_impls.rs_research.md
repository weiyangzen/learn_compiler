# Research: sources/rust/tests/ui/derives/eq-ord/internal_eq_trait_method_impls.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `internal_eq_trait_method_impls` in
the `eq-ord` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `PartialEq, Eq`, `PartialEq`, `Eq`
- declared items: struct Bad (line 2), impl PartialEq for Bad (line 4), fn eq (line 5), impl Eq for Bad (line 10), fn assert_receiver_is_total_eq (line 11), struct Good (line 17), struct Good2 (line 20), impl Eq for Good2 (line 22), struct Foo (line 24), trait SameName (line 26), fn assert_receiver_is_total_eq (line 27), impl SameName for Foo (line 30); 4 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 5
diagnostic markers, with 4 errors, 1 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `deny(deprecated, internal_eq_trait_method_impls)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 4 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 48 lines
