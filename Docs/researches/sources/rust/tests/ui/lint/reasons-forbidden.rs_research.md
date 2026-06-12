# Research: sources/rust/tests/ui/lint/reasons-forbidden.rs

## Purpose
reasons-forbidden.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unsafe_code, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unsafe_code, NOTE, level, set, here, the, plus 3 more
- crate attributes: #![forbid(
- item attributes: #[allow(unsafe_code)]
- declared items: use std, fn main

## Control Flow
- Source-level flow centers on unsafe blocks or unsafe items.
- Key declarations encountered by the compiler include use std, fn main.
- The first diagnostic expectation is `//~^ NOTE \`forbid\` level set here`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::ptr
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -Z deduplicate-diagnostics=true
- Expected diagnostics: NOTE=5, ERROR=2
