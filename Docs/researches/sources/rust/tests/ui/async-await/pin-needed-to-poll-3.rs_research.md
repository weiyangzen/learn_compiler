# Research: sources/rust/tests/ui/async-await/pin-needed-to-poll-3.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/pin-needed-to-poll-3.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `poll`, `main`, `FutureWrapper`, `Output`, `parameter`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR no method named `poll` found for type parameter `F` in the current scope`.

## Dependencies
Imports and external crates: `std::{ future::Future, pin::Pin, task::{Context, Poll}, }`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 25 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
