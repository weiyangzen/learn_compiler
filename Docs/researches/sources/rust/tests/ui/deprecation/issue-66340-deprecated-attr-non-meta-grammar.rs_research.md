# Research: sources/rust/tests/ui/deprecation/issue-66340-deprecated-attr-non-meta-grammar.rs

## Purpose
This UI test checks deprecation diagnostics for `issue-66340-deprecated-attr-non-meta-grammar`. It exercises
how `#[deprecated]` and staged deprecation metadata are reported across expressions, macros, derives,
associated items, fields, main functions, suggestions, or invalid attribute grammar. Source comments add this
intent: The original problem in #66340 was that `find_deprecation_generic` called `attr.meta().unwrap()` under
the assumption that the attribute was a well-formed `MetaItem`.

## Important APIs/Data Structures
- deprecated attributes: 1 occurrences
- declared items: fn main (line 5), fn foo (line 11)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- No explicit external dependency is declared in the source; the test relies on the standard/core prelude and the rustc UI harness.

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 11 lines
