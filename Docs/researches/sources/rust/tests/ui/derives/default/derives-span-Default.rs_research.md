# Research: sources/rust/tests/ui/derives/default/derives-span-Default.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `derives-span-Default` in the
`default` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: Check
that all the derives have spans that point to the fields, rather than the #[derive(Default)] line.

## Important APIs/Data Structures
- derive attributes: `Default`
- declared items: struct Error (line 4), struct Struct (line 7), struct TupleStruct (line 12), fn main (line 16)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 2
diagnostic markers, with 2 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 16 lines
