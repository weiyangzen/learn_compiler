# Research: sources/rust/tests/ui/lint/lint-nonstandard-style-unicode-3.rs

## Purpose
lint-nonstandard-style-unicode-3.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_upper_case_globals, nonstandard_style using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, non_upper_case_globals
- crate attributes: #![allow(dead_code)], #![forbid(non_upper_case_globals)]
- referenced APIs/types: Some
- declared items: static ラ, static τεχ, static __密__封__线__内__禁__止__答__题__, static ძალა_ერთობაშია, static ǋ, fn main

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include static ラ, static τεχ, static __密__封__线__内__禁__止__答__题__, static ძალა_ერთობაშია, static ǋ, fn main.
- The first diagnostic expectation is `//~^ ERROR static variable \`τεχ\` should have an upper case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3, WARN=1
