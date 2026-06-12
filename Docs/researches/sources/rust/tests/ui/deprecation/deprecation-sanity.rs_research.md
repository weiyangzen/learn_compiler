# Research: sources/rust/tests/ui/deprecation/deprecation-sanity.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecation-sanity`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar. Source comments add this intent: Various checks that
deprecation attributes are used correctly

## Important APIs/Data Structures
- deprecated attributes: 11 occurrences
- declared items: mod bogus_attribute_types_1 (line 5), fn f1 (line 7), fn f2 (line 10), fn f3 (line 13), fn f5 (line 16), fn f6 (line 19), fn f7 (line 22), fn f8 (line 25), fn multiple1 (line 30), fn f1 (line 33), struct X (line 35), impl Default for X (line 39); 3 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 11
diagnostic markers, with 10 errors, 1 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- crate lint/config attrs: `deny(unused_attributes)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 10 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 50 lines
