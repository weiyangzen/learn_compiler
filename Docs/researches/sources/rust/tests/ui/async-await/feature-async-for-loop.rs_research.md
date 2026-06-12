# Research: sources/rust/tests/ui/async-await/feature-async-for-loop.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/feature-async-for-loop.rs`. It enables `async_iter_from_iter, async_iterator`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `g`, `main`.
Attributes and feature gates: `feature`, `cfg`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR `for await` loops are experimental`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 23 source lines; 2 `async` tokens; 0 `.await` tokens; 2 attribute lines; 2 inline diagnostic markers.
