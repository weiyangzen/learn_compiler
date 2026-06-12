# Research: sources/rust/tests/ui/async-await/missing-return-in-async-block.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/missing-return-in-async-block.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `bar`, `main`, `S`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, `manual `Future::poll` or polling helpers`.
Inline diagnostics/signals: `ERROR mismatched types`.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`.
Compile-test directives: `run-rustfix`, `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 22 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 2 inline diagnostic markers.
