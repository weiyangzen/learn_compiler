# Research: sources/rust/tests/ui/lint/lint-forbid-internal-unsafe.rs

## Purpose
lint-forbid-internal-unsafe.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unsafe_code using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unsafe_code
- crate attributes: #![forbid(unsafe_code)], #![feature(allow_internal_unsafe)]
- item attributes: #[allow_internal_unsafe]
- referenced APIs/types: macro_rules
- declared items: fn main

## Control Flow
- Source-level flow centers on macro expansion, unsafe blocks or unsafe items, constant/static item handling.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ ERROR: \`allow_internal_unsafe\` allows defining`, anchoring the lint flow for this test.

## Dependencies
- feature gates: allow_internal_unsafe

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- Expected diagnostics: ERROR=2
