# Research: sources/rust/tests/ui/async-await/proper-span-for-type-error.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/proper-span-for-type-error.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `a`, `foo`, `main`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`.
Inline diagnostics/signals: `ERROR mismatched types`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`, `run-rustfix`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 11 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
