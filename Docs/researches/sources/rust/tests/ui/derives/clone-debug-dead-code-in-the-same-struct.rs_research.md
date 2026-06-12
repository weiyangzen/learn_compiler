# Research: sources/rust/tests/ui/derives/clone-debug-dead-code-in-the-same-struct.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `clone-debug-dead-code-in-the-same-
struct` in the `derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions,
associated types, bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- derive attributes: `Debug`
- declared items: struct Whatever (line 4), fn main (line 12)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `forbid(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 12 lines
