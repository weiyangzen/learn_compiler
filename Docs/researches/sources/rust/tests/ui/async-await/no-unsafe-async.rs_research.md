# Research: sources/rust/tests/ui/async-await/no-unsafe-async.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/no-unsafe-async.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `g`, `f`, `main`, `S`, `impl S`.
Attributes and feature gates: `cfg`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `ERROR expected one of `extern` or `fn`, found keyword `async``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 13 source lines; 4 `async` tokens; 0 `.await` tokens; 2 attribute lines; 2 inline diagnostic markers.
