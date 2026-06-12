# Research: sources/rust/tests/ui/async-await/move-part-await-return-rest-tuple.rs

## Purpose
This build-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/move-part-await-return-rest-tuple.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `move_part_await_return_rest_tuple`, `echo`, `lib`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `macros or macro expansion`, `compile-time constants or const generics`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `build-pass`, `edition:2018`, `compile-flags: --crate-type lib`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 12 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
