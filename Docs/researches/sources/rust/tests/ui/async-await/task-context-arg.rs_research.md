# Research: sources/rust/tests/ui/async-await/task-context-arg.rs

## Purpose
This build-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/task-context-arg.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `recv_unit`, `poll_recv`.
Attributes and feature gates: `crate_type`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition:2021`, `compile-flags: -Cdebuginfo=2`, `build-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 25 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
