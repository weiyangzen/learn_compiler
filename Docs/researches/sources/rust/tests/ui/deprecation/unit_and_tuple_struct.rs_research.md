# Research: sources/rust/tests/ui/deprecation/unit_and_tuple_struct.rs

## Purpose
This UI test checks deprecation diagnostics for `unit_and_tuple_struct`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- deprecated attributes: 1 occurrences
- declared items: mod a (line 4), struct Foo (line 5), struct Bar (line 6), struct Baz (line 7), enum Enum (line 9), fn main (line 31)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 12
diagnostic markers, with 12 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- imports: `use a::Foo`; `use a::Bar`; `use a::Baz`; `use a::Enum::VFoo`; `use a::Enum::VBar`; `use a::Enum::VBaz`
- crate lint/config attrs: `deny(deprecated)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 12 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 45 lines
