# Research: sources/rust/tests/ui/async-await/for-await-consumes-iter.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/for-await-consumes-iter.rs`. It enables `async_iterator, async_iter_from_iter, async_for_loop`.

## Important APIs/Data Structures
Named items and implementation surfaces: `real_main`, `main`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: use of moved value: `iter``.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 20 source lines; 1 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
