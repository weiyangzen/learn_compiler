# Research: sources/rust/tests/ui/async-await/field-assign-nonsend.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/field-assign-nonsend.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `handle`, `send_element`, `parse`, `parse_info`, `assert_send`, `main`, `InfoResult`, `Agent`, `Element`, `impl Agent`.
Attributes and feature gates: `allow`, `derive`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR cannot be sent between threads safely`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 44 source lines; 2 `async` tokens; 1 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
