# Research: sources/rust/tests/ui/lint/renamed-lints-still-apply.rs

## Purpose
renamed-lints-still-apply.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises renamed_and_removed_lints, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: single_use_lifetime, renamed_and_removed_lints
- crate attributes: #![deny(single_use_lifetime)]
- declared items: fn _foo

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn _foo.
- The first diagnostic expectation is `//~^ WARNING renamed`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: --crate-type lib
- Expected diagnostics: WARNING=1, NOTE=4, ERROR=1
