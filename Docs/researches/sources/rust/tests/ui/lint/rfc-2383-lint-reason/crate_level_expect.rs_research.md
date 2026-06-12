# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/crate_level_expect.rs

## Purpose
crate_level_expect.rs is a check-pass UI test for lint expectation reason coverage. It exercises unused, unfulfilled_lint_expectations, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, unused_mut, unfulfilled_lint_expectations, unused_variables
- crate attributes: #![warn(unused)], #![expect(unused_mut)], #![expect(unused_variables)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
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
- Expected diagnostics: WARNING=1, NOTE=1
