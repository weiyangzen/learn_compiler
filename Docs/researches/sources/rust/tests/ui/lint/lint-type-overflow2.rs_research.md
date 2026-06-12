# Research: sources/rust/tests/ui/lint/lint-type-overflow2.rs

## Purpose
lint-type-overflow2.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises overflowing_literals, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: overflowing_literals
- crate attributes: #![feature(f16)], #![feature(f128)], #![deny(overflowing_literals)]
- declared items: fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `let x2: i8 = --128; //~ ERROR literal out of range for \`i8\``, anchoring the lint flow for this test.

## Dependencies
- feature gates: f16, f128

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -O
- Expected diagnostics: ERROR=9, WARN=1
