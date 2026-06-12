# Research: sources/rust/tests/ui/lint/must_not_suspend/boxed.rs

## Purpose
boxed.rs is a diagnostic-emitting UI test for must_not_suspend lint coverage. It exercises must_not_suspend using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: must_not_suspend
- crate attributes: #![feature(must_not_suspend)], #![deny(must_not_suspend)]
- item attributes: #[must_not_suspend = "You gotta use Umm's, ya know?"]
- referenced APIs/types: Box, async, await
- declared items: struct Umm, fn bar, fn other, fn uhoh, fn main

## Control Flow
- Source-level flow centers on async/await suspension points.
- Key declarations encountered by the compiler include struct Umm, fn bar, fn other, fn uhoh, fn main.
- The first diagnostic expectation is `let _guard = bar(); //~ ERROR boxed \`Umm\` held across`, anchoring the lint flow for this test.

## Dependencies
- feature gates: must_not_suspend

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- UI directives: //@ edition:2018
- Expected diagnostics: ERROR=1
