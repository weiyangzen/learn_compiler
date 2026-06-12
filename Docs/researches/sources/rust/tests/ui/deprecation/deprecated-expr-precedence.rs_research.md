# Research: sources/rust/tests/ui/deprecation/deprecated-expr-precedence.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecated-expr-precedence`. It exercises how `#[deprecated]`
and staged deprecation metadata are reported across expressions, macros, derives, associated items, fields,
main functions, suggestions, or invalid attribute grammar. Source comments add this intent: Regression test
for issue 142649

## Important APIs/Data Structures
- deprecated attributes: 1 occurrences
- declared items: fn public (line 5)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 3
diagnostic markers, with 1 errors, 2 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- compile flags: `//@ compile-flags: --crate-type=lib`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ check-fail`; `//@ compile-flags: --crate-type=lib`
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 2 warning markers, 0 help markers, 0 note markers
- source size signal: 10 lines
