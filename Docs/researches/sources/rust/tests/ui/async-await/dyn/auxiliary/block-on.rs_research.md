# Research: sources/rust/tests/ui/async-await/dyn/auxiliary/block-on.rs

## Purpose
This compile-pass UI test exercises dynamic dispatch and object/pointer behavior around async futures in `sources/rust/tests/ui/async-await/dyn/auxiliary/block-on.rs`. It enables `async_closure, noop_waker`.

## Important APIs/Data Structures
Named items and implementation surfaces: `block_on`, `impl Future<Output = T>) -> T`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::pin`, `std::task::*`.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to auxiliary crate/module consumed by neighboring UI tests, edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 20 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
