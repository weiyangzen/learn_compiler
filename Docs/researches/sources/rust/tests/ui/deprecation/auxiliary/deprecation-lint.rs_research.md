# Research: sources/rust/tests/ui/deprecation/auxiliary/deprecation-lint.rs

## Purpose
This auxiliary crate supplies deprecated items used by neighboring deprecation lint tests. Its role is to
expose functions, methods, traits, fields, variants, macros, and modules with stable and deprecated attributes
so cross-crate linting can be exercised.

## Important APIs/Data Structures
- feature gates: `deprecated`
- deprecated attributes: 20 occurrences
- declared items: fn deprecated (line 4), fn deprecated_text (line 6), struct MethodTester (line 8), impl MethodTester (line 10), fn method_deprecated (line 12), fn method_deprecated_text (line 14), trait Trait (line 17), fn trait_deprecated (line 19), fn trait_deprecated_text (line 21), trait DeprecatedTrait (line 25), impl Trait for MethodTester (line 27), struct DeprecatedStruct (line 30); 17 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `deprecated`

## Integration Points
- Integrated as a rustc UI test in the `deprecation auxiliary` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Acts as an auxiliary crate for other listed tests rather than a standalone UI entry point.
- Connects to lint/stability checking, macro expansion, path resolution, field lookup, and staged deprecation metadata handling.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Deprecation tests are sensitive to staged-version comparisons, macro expansion contexts, and whether lint levels are inherited or overridden.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: none inline in this source
- source size signal: 98 lines
