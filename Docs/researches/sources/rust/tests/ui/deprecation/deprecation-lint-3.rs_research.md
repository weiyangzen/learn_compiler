# Research: sources/rust/tests/ui/deprecation/deprecation-lint-3.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecation-lint-3`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- declared items: fn main (line 11)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- imports: `extern crate deprecation_lint`; `use deprecation_lint::*`
- auxiliary builds: `//@ aux-build:deprecation-lint.rs`
- crate lint/config attrs: `deny(deprecated)`, `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ aux-build:deprecation-lint.rs`
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 14 lines
