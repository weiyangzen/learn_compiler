# Research: sources/rust/tests/ui/async-await/unsized-across-await.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/unsized-across-await.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `g`, `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR the size for values of type `dyn std::fmt::Display` cannot be known at compilation time`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 13 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
