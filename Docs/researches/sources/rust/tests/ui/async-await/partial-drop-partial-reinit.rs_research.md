# Research: sources/rust/tests/ui/async-await/partial-drop-partial-reinit.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/partial-drop-partial-reinit.rs`. It enables `negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `gimme_send`, `drop`, `foo`, `body`, `bar`, `NotSend`, `impl Drop for NotSend`, `impl !Send for NotSend`.
Attributes and feature gates: `feature`, `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR cannot be sent between threads safely`, `| NOTE cannot be sent`, `| NOTE bound introduced by`, `| NOTE appears within the type`, `^ NOTE required by this bound`, `| NOTE required by a bound`, `^ NOTE used within this `async` fn body`, `| NOTE within this `impl Future`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 36 source lines; 3 `async` tokens; 1 `.await` tokens; 2 attribute lines; 8 inline diagnostic markers.
