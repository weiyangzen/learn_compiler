# Research: sources/rust/tests/ui/async-await/issue-64130-non-send-future-diags.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-64130-non-send-future-diags.rs`. It enables `must_not_suspend`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is_send`, `foo`, `bar`, `baz`, `main`.
Attributes and feature gates: `feature`, `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR future cannot be sent between threads safely`.

## Dependencies
Imports and external crates: `std::sync::Mutex`.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 25 source lines; 4 `async` tokens; 2 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
