# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/expect_tool_lint_rfc_2383.rs

## Purpose
expect_tool_lint_rfc_2383.rs is a check-pass UI test for lint expectation reason coverage. It exercises unfulfilled_lint_expectations, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: rustdoc::missing_crate_level_docs, dead_code, invalid_nan_comparisons, unfulfilled_lint_expectations, rustdoc::broken_intra_doc_links, rustdoc::invalid_html_tags, plus 5 more
- crate attributes: #![expect(rustdoc::missing_crate_level_docs)]
- item attributes: #[expect(dead_code)], #[expect(invalid_nan_comparisons)], #[expect(dead_code)], #[expect(invalid_nan_comparisons)], #[expect(rustdoc::broken_intra_doc_links)], #[expect(rustdoc::invalid_html_tags)], plus 6 more
- declared items: mod rustc_ok, fn rustc_lints, mod rustc_warn, fn rustc_lints, mod rustdoc_ok, fn foo, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include mod rustc_ok, fn rustc_lints, mod rustc_warn, fn rustc_lints, mod rustdoc_ok, fn foo, plus 2 more.
- The first diagnostic expectation is `//~^ WARNING this lint expectation is unfulfilled [unfulfilled_lint_expectations]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Touches tool-lint registration/expectation paths rather than only built-in lint names.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARNING=3, NOTE=2
