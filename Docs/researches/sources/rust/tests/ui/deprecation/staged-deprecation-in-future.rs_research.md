# Research: sources/rust/tests/ui/deprecation/staged-deprecation-in-future.rs

## Purpose
This UI test checks deprecation diagnostics for `staged-deprecation-in-future`. It exercises how
`#[deprecated]` and staged deprecation metadata are reported across expressions, macros, derives, associated
items, fields, main functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- feature gates: `staged_api`
- deprecated attributes: 2 occurrences
- declared items: struct S1 (line 9), struct S2 (line 13), fn main (line 15)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 2
diagnostic markers, with 2 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `staged_api`
- crate lint/config attrs: `deny(deprecated_in_future)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 18 lines
