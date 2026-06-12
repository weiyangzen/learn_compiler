# Research: sources/rust/tests/ui/async-await/interior-with-const-generic-expr.rs

## Purpose
This run-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/interior-with-const-generic-expr.rs`. It enables `generic_const_exprs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `concat`, `reverse`, `test`, `A`, `B`.
Attributes and feature gates: `allow`, `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `macros or macro expansion`, `generic/lifetime constraints`, `compile-time constants or const generics`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`, `run-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 26 source lines; 2 `async` tokens; 1 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
