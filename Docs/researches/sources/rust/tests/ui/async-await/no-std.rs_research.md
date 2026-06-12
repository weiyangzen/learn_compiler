# Research: sources/rust/tests/ui/async-await/no-std.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/no-std.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `a`, `main`, `impl Future)`.
Attributes and feature gates: `no_std`, `crate_type`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `core::future::Future`.
Compile-test directives: `edition:2018`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 13 source lines; 1 `async` tokens; 1 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
