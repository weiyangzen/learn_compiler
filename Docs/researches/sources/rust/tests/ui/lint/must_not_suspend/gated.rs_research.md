# Research: sources/rust/tests/ui/lint/must_not_suspend/gated.rs

## Purpose
gated.rs is a check-pass UI test for must_not_suspend lint coverage. It exercises must_not_suspend, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: must_not_suspend
- crate attributes: #![deny(must_not_suspend)]
- referenced APIs/types: Mutex, async, await
- declared items: fn other, fn uhoh, fn main

## Control Flow
- Source-level flow centers on async/await suspension points.
- Key declarations encountered by the compiler include fn other, fn uhoh, fn main.
- The first diagnostic expectation is `//~^ WARNING unknown lint: \`must_not_suspend\``, anchoring the lint flow for this test.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- UI directives: //@ check-pass; //@ edition:2018
- Expected diagnostics: WARNING=1
