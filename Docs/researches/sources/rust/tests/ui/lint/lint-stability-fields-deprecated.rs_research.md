# Research: sources/rust/tests/ui/lint/lint-stability-fields-deprecated.rs

## Purpose
lint-stability-fields-deprecated.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises deprecated, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated, dead_code
- crate attributes: #![deny(deprecated)], #![allow(dead_code)], #![feature(staged_api, unstable_test_feature)], #![stable(feature = "rust1", since = "1.0.0")]
- item attributes: #[stable(feature = "rust1", since = "1.0.0")], #[unstable(feature = "unstable_test_feature", issue = "none")], #[deprecated(since = "1.0.0", note = "text")], #[unstable(feature = "unstable_test_feature", issue = "none")], #[stable(feature = "rust1", since = "1.0.0")], #[stable(feature = "rust1", since = "1.0.0")] u8,, plus 6 more
- referenced APIs/types: extern
- declared items: mod cross_crate, extern crate lint_stability_fields, use self, fn foo, mod this_crate, struct Stable, plus 2 more

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include mod cross_crate, extern crate lint_stability_fields, use self, fn foo, mod this_crate, struct Stable, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR use of deprecated field`, anchoring the lint flow for this test.

## Dependencies
- imports: use self::lint_stability_fields::*
- extern crates/items: extern crate lint_stability_fields
- feature gates: staged_api, unstable_test_feature
- aux-build: lint_stability_fields.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ aux-build:lint_stability_fields.rs
- Expected diagnostics: ERROR=62
