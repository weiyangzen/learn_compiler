# Research: sources/rust/tests/ui/deprecation/deprecation-lint-nested.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecation-lint-nested`. It exercises how `#[deprecated]`
and staged deprecation metadata are reported across expressions, macros, derives, associated items, fields,
main functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- deprecated attributes: 10 occurrences
- declared items: fn issue_35128 (line 5), fn issue_35128_minimal (line 10), static FOO (line 11), mod silent (line 16), type DeprecatedType (line 17), struct DeprecatedStruct (line 18), fn deprecated_fn (line 19), trait DeprecatedTrait (line 20), static DEPRECATED_STATIC (line 21), const DEPRECATED_CONST (line 22), struct Foo (line 24), impl DeprecatedTrait for Foo (line 26); 16 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `deny(deprecated)`, `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 71 lines
