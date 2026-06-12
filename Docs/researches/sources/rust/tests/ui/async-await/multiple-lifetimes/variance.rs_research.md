# Research: sources/rust/tests/ui/async-await/multiple-lifetimes/variance.rs

## Purpose
This run-pass UI test exercises multiple lifetime relationships captured by async function futures in `sources/rust/tests/ui/async-await/multiple-lifetimes/variance.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `where`, `lotsa_lifetimes`, `take_any`, `identify`, `give_back`, `main`, `u8`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `generic/lifetime constraints`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`, `run-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 15 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
