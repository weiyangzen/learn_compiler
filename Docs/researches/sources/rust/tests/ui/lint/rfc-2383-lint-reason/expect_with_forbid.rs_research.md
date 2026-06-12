# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/expect_with_forbid.rs

## Purpose
expect_with_forbid.rs is a diagnostic-emitting UI test for lint expectation reason coverage. It exercises unused, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_variables, while_true
- item attributes: #[forbid(unused_variables)], #[expect(unused_variables)], #[forbid(while_true)], #[expect(while_true)]
- declared items: fn expect_forbidden_lint_1, fn expect_forbidden_lint_2, fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn expect_forbidden_lint_1, fn expect_forbidden_lint_2, fn main.
- The first diagnostic expectation is `//~^ NOTE \`forbid\` level set here`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -Zdeduplicate-diagnostics=yes
- Expected diagnostics: NOTE=5, ERROR=3, HELP=1
