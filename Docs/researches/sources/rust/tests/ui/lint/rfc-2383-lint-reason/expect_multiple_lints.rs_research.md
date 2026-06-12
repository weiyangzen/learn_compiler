# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/expect_multiple_lints.rs

## Purpose
expect_multiple_lints.rs is a check-pass UI test for lint expectation reason coverage. It exercises unused, warnings, unfulfilled_lint_expectations, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, unused_variables, unused_mut, while_true, unfulfilled_lint_expectations
- crate attributes: #![warn(unused)]
- item attributes: #[expect(unused_variables, unused_mut, while_true)], #[expect(unused_variables, unused_mut, while_true)], #[expect(unused_variables, unused_mut, while_true)], #[expect(unused, while_true)], #[expect(unused, while_true)]
- declared items: fn check_multiple_lints_1, fn check_multiple_lints_2, fn check_multiple_lints_3, fn check_multiple_lints_with_lint_group_1, fn check_multiple_lints_with_lint_group_2, fn main

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include fn check_multiple_lints_1, fn check_multiple_lints_2, fn check_multiple_lints_3, fn check_multiple_lints_with_lint_group_1, fn check_multiple_lints_with_lint_group_2, fn main.
- The first diagnostic expectation is `//~^ WARNING this lint expectation is unfulfilled [unfulfilled_lint_expectations]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARNING=8, NOTE=1
