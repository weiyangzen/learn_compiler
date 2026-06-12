# Research: sources/rust/tests/ui/lint/lint-double-negations-macro.rs

## Purpose
lint-double-negations-macro.rs is a check-pass UI test for Rust UI lint coverage. It exercises check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: macro_rules
- declared items: fn main

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `--$e //~ WARN use of a double negation`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARN=1
