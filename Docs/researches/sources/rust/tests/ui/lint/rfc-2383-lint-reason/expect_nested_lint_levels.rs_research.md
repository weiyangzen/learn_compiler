# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/expect_nested_lint_levels.rs

## Purpose
expect_nested_lint_levels.rs is a diagnostic-emitting UI test for lint expectation reason coverage. It exercises unused, unfulfilled_lint_expectations using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_mut, WARNING, this, lint, expectation, is, plus 10 more
- crate attributes: #![warn(unused_mut)]
- item attributes: #[expect(, #[allow(, #[expect(, #[warn(, #[expect(unused_variables)], #[forbid(unused_variables)]
- declared items: mod foo, fn bar, mod oof, fn bar, fn check_expect_then_forbid, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include mod foo, fn bar, mod oof, fn bar, fn check_expect_then_forbid, fn main.
- The first diagnostic expectation is `//~^ WARNING this lint expectation is unfulfilled [unfulfilled_lint_expectations]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: WARNING=4, NOTE=6, HELP=2, ERROR=1
