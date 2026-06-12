# Research: sources/rust/tests/ui/async-await/issues/issue-67611-static-mut-refs.rs

## Purpose
This build-pass UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-67611-static-mut-refs.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is_send_sync`, `fun`, `main`, `mut`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `compile-time constants or const generics`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `build-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 38 source lines; 9 `async` tokens; 6 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
