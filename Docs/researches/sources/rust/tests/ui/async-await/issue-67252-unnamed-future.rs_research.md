# Research: sources/rust/tests/ui/async-await/issue-67252-unnamed-future.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issue-67252-unnamed-future.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `spawn`, `poll`, `foo`, `main`, `AFuture`, `Output`, `impl Future for AFuture`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR future cannot be sent between threads safely`.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`, `std::task::{Context, Poll}`.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 25 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
