# Research: sources/rust/tests/ui/async-await/issues/issue-78938-async-block.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-78938-async-block.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `game_loop`, `spawn`, `poll`, `main`, `JoinHandle`, `Output`, `impl Future for JoinHandle`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR E0373`.

## Dependencies
Imports and external crates: `std::{sync::Arc, future::Future, pin::Pin, task::{Context, Poll}}`.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 33 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
