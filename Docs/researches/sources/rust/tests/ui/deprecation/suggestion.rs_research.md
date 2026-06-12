# Research: sources/rust/tests/ui/deprecation/suggestion.rs

## Purpose
This UI test checks deprecation diagnostics for `suggestion`. It exercises how `#[deprecated]` and staged
deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar.

## Important APIs/Data Structures
- feature gates: `staged_api`, `deprecated_suggestion`
- deprecated attributes: 2 occurrences
- declared items: struct Foo (line 11), impl Foo (line 13), fn deprecated (line 20), fn replacement (line 22), mod bar (line 25), fn deprecated (line 32), fn replacement (line 34), fn main (line 37)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 2
diagnostic markers, with 2 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `staged_api`, `deprecated_suggestion`
- crate lint/config attrs: `deny(deprecated)`, `allow(dead_code)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ run-rustfix`
- harness expectation: `compile-fail`
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 43 lines
