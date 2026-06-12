# Research: sources/rust/tests/ui/derives/deriving-with-repr-packed.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-with-repr-packed` in the
`derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated types,
bounds, helper attributes, or runtime correctness of derived methods. Source comments add this intent: Check
that deriving certain builtin traits on certain packed structs cause errors. To avoid potentially misaligned
references, field copies must be used, which involves adding `T: Copy` bounds. This one is fine because the
fields all impl `Copy`. This one is fine because it's not packed.

## Important APIs/Data Structures
- derive attributes: `Copy, Clone, Default, PartialEq, Eq`, `Default, Hash`, `Debug, Default`, `Debug`
- declared items: struct Foo (line 7), struct Bar (line 12), struct Y (line 16), struct X (line 22), struct FlexZeroSlice (line 27), struct WithStr (line 36), fn main (line 43)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 5
diagnostic markers, with 5 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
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
- expected diagnostics: 5 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 43 lines
