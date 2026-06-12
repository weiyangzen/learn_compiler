# Research: sources/rust/tests/ui/async-await/track-caller/async-closure-gate.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/track-caller/async-closure-gate.rs`. It enables `stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `foo`, `foo2`, `foo3`, `foo4`, `foo5`.
Attributes and feature gates: `feature`, `cfg_attr`, `track_caller`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`.
Inline diagnostics/signals: `^ ERROR `#[track_caller]` on closures is currently unstable [E0658]`, `^ ERROR mismatched types`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`, `revisions: afn nofeat`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 52 source lines; 7 `async` tokens; 0 `.await` tokens; 5 attribute lines; 8 inline diagnostic markers.
