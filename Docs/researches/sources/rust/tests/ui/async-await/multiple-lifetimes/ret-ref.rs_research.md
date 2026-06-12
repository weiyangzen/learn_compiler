# Research: sources/rust/tests/ui/async-await/multiple-lifetimes/ret-ref.rs

## Purpose
This diagnostic UI test exercises multiple lifetime relationships captured by async function futures in `sources/rust/tests/ui/async-await/multiple-lifetimes/ret-ref.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `multiple_named_lifetimes`, `future_live`, `just_return_live`, `after_both_dead`, `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR cannot assign`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 44 source lines; 5 `async` tokens; 3 `.await` tokens; 0 attribute lines; 3 inline diagnostic markers.
