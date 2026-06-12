# Research: sources/rust/tests/ui/async-await/for-await-passthrough.rs

## Purpose
This run-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/for-await-passthrough.rs`. It enables `async_iterator, async_iter_from_iter, async_for_loop, gen_blocks`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_iter`, `real_main`, `main`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `manual `Future::poll` or polling helpers`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-pass`, `edition: 2024`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 27 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
