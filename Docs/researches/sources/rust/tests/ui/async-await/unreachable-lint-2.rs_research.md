# Research: sources/rust/tests/ui/async-await/unreachable-lint-2.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/unreachable-lint-2.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `endless`, `main`.
Attributes and feature gates: `deny`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR unreachable statement`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 15 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
