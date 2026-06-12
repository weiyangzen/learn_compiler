# Research: sources/rust/tests/ui/async-await/pin-needed-to-poll.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/pin-needed-to-poll.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `poll`, `drop`, `sleep`, `new`, `main`, `Sleep`, `MyFuture`, `Output`, `impl Future for Sleep`, `impl Drop for Sleep`, `impl MyFuture`, `impl Future for MyFuture`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR no method named `poll` found for struct `Sleep` in the current scope`.

## Dependencies
Imports and external crates: `std::{ future::Future, pin::Pin, task::{Context, Poll}, }`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 47 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
