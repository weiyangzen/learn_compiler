# Research: sources/rust/tests/ui/async-await/unused-lifetime.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/unused-lifetime.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_wrong_without_args`, `async_wrong_1_lifetime`, `async_wrong_2_lifetimes`, `async_right_1_lifetime`, `async_right_2_lifetimes`, `async_right_trait_bound_lifetime`, `wrong_without_args`, `wrong_1_lifetime`, `wrong_2_lifetimes`, `right_1_lifetime`, `right_2_lifetimes`, `right_trait_bound_lifetime`; plus 1 more.
Attributes and feature gates: `deny`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `generic/lifetime constraints`.
Inline diagnostics/signals: `ERROR lifetime parameter `'a` never used`, `ERROR lifetime parameter `'b` never used`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 39 source lines; 7 `async` tokens; 0 `.await` tokens; 1 attribute lines; 6 inline diagnostic markers.
