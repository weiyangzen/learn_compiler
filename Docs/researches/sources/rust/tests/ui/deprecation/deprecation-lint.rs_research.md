# Research: sources/rust/tests/ui/deprecation/deprecation-lint.rs

## Purpose
This UI test checks deprecation diagnostics for `deprecation-lint`. It exercises how `#[deprecated]` and
staged deprecation metadata are reported across expressions, macros, derives, associated items, fields, main
functions, suggestions, or invalid attribute grammar. Source comments add this intent: At the moment, the lint
checker only checks stability in the arguments of macros. Eventually, we will want to lint the contents of the
macro in the module *defining* it. Also, stability levels on macros themselves are not yet linted. all fine

## Important APIs/Data Structures
- feature gates: `staged_api`
- derive attributes: `Debug`
- deprecated attributes: 25 occurrences
- declared items: mod cross_crate (line 9), fn test (line 12), type Foo (line 13), fn test_method_param (line 63), fn test_method_object (line 74), struct S (line 79), impl DeprecatedTrait for S (line 81), trait LocalTrait (line 82), fn foo (line 84), mod inheritance (line 158), fn test_inheritance (line 161), mod this_crate (line 166); 50 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 123
diagnostic markers, with 123 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `staged_api`
- imports: `extern crate deprecation_lint`; `use deprecation_lint::*`; `use self::nested`
- auxiliary builds: `//@ aux-build:deprecation-lint.rs`
- crate lint/config attrs: `deny(deprecated)`, `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `deprecation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- directives: `//@ aux-build:deprecation-lint.rs`
- harness expectation: `compile-fail`
- expected diagnostics: 123 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 454 lines
