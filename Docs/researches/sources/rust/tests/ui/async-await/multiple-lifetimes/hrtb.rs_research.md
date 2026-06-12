# Research: sources/rust/tests/ui/async-await/multiple-lifetimes/hrtb.rs

## Purpose
This check-pass UI test exercises multiple lifetime relationships captured by async function futures in `sources/rust/tests/ui/async-await/multiple-lifetimes/hrtb.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `multiple_hrtb_and_single_named_lifetime_ok`, `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::ops::Add`.
Compile-test directives: `edition:2018`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 14 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
