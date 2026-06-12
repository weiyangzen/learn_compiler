# Research: sources/rust/tests/ui/lint/no-mangle-generic-const-suggestion-suppressed.rs

## Purpose
no-mangle-generic-const-suggestion-suppressed.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: incomplete_features, no_mangle_const_items
- crate attributes: #![feature(generic_const_items)], #![allow(incomplete_features)], #![deny(no_mangle_const_items)]
- item attributes: #[unsafe(no_mangle)], #[no_mangle], #[unsafe(no_mangle)]
- declared items: trait Trait, const ASSOC, const WHERE_BOUND, const _, const GENERIC, fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs, unsafe blocks or unsafe items, constant/static item handling.
- Key declarations encountered by the compiler include trait Trait, const ASSOC, const WHERE_BOUND, const _, const GENERIC, fn main.
- The first diagnostic expectation is `//~^ ERROR: const items should never be \`#[no_mangle]\``, anchoring the lint flow for this test.

## Dependencies
- feature gates: generic_const_items

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3
