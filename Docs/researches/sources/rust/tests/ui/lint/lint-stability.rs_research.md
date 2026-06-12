# Research: sources/rust/tests/ui/lint/lint-stability.rs

## Purpose
lint-stability.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises deprecated, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated, dead_code
- crate attributes: #![allow(deprecated)], #![allow(dead_code)], #![feature(staged_api)], #![stable(feature = "rust1", since = "1.0.0")]
- item attributes: #[macro_use], #[unstable(feature = "unstable_test_feature", issue = "none")], #[deprecated(since = "1.0.0", note = "text")], #[unstable(feature = "unstable_test_feature", issue = "none")], #[deprecated(since = "1.0.0", note = "text")], #[stable(feature = "rust1", since = "1.0.0")], plus 6 more
- referenced APIs/types: extern
- declared items: extern crate lint_stability, mod cross_crate, extern crate stability_cfg1, extern crate stability_cfg2, use lint_stability, fn test, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include extern crate lint_stability, mod cross_crate, extern crate stability_cfg1, extern crate stability_cfg2, use lint_stability, fn test, plus 2 more.
- The first diagnostic expectation is `extern crate stability_cfg2; //~ ERROR use of unstable library feature`, anchoring the lint flow for this test.

## Dependencies
- imports: use lint_stability::*, use self::inherited_stability::*; //~ ERROR use of unstable library feature
- extern crates/items: extern crate lint_stability, extern crate stability_cfg1, extern crate stability_cfg2; //~ ERROR use of unstable library feature, extern crate inherited_stability; //~ ERROR use of unstable library feature
- feature gates: staged_api
- aux-build: lint_stability.rs, inherited_stability.rs, stability_cfg1.rs, stability-cfg2.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ aux-build:lint_stability.rs; //@ aux-build:inherited_stability.rs; //@ aux-build:stability_cfg1.rs; //@ aux-build:stability-cfg2.rs
- Expected diagnostics: ERROR=43
