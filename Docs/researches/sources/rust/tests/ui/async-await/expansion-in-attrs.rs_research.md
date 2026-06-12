# Research: sources/rust/tests/ui/async-await/expansion-in-attrs.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/expansion-in-attrs.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `main`, `with_doc`.
Attributes and feature gates: `doc`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 13 source lines; 1 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
