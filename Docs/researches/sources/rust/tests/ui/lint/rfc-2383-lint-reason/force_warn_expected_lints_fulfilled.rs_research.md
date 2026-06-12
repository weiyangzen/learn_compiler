# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/force_warn_expected_lints_fulfilled.rs

## Purpose
force_warn_expected_lints_fulfilled.rs is a check-pass UI test for lint expectation reason coverage. It exercises unused, check_pass behavior, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: while_true, unused_variables, unused
- item attributes: #[expect(while_true)], #[expect(unused_variables, reason="<this should fail and display this reason>")], #[expect(unused)], #[allow(unused_variables)], #[expect(unused_variables)]
- declared items: fn expect_early_pass_lint, fn check_specific_lint, fn check_multiple_lints_with_lint_group, fn check_expect_overrides_allow_lint_level, fn main

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include fn expect_early_pass_lint, fn check_specific_lint, fn check_multiple_lints_with_lint_group, fn check_expect_overrides_allow_lint_level, fn main.
- The first diagnostic expectation is `//~^ WARNING denote infinite loops with \`loop { ... }\` [while_true]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: --force-warn while_true; //@ compile-flags: --force-warn unused_variables; //@ compile-flags: --force-warn unused_mut; //@ check-pass; //@ ignore-parallel-frontend `note`s on different source lines
- Expected diagnostics: WARNING=5, NOTE=3, HELP=5
