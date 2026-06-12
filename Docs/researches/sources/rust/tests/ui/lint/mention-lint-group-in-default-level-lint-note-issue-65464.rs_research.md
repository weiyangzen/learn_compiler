# Research: sources/rust/tests/ui/lint/mention-lint-group-in-default-level-lint-note-issue-65464.rs

## Purpose
mention-lint-group-in-default-level-lint-note-issue-65464.rs is a check-pass UI test for Rust UI lint coverage. It exercises non_snake_case, nonstandard_style, unused, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case, nonstandard_style
- item attributes: #[warn(nonstandard_style)] //~ NOTE the lint level is defined here
- declared items: fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ WARN [non_snake_case]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARN=2, NOTE=3
