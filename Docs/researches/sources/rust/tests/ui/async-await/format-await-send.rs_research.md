# Research: sources/rust/tests/ui/async-await/format-await-send.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/format-await-send.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `build_string`, `helper`, `main`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `core::future::Future`, `core::pin::Pin`.
Compile-test directives: `check-pass`, `edition: 2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 24 source lines; 3 `async` tokens; 1 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
