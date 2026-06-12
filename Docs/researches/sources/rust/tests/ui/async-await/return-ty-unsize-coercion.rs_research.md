# Research: sources/rust/tests/ui/async-await/return-ty-unsize-coercion.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/return-ty-unsize-coercion.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `unsize_trait_coercion`, `sync_example`, `async_example`, `unsize_slice_coercion`, `unsize_slice_str_coercion`, `main`, `str`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::fmt::Debug`.
Compile-test directives: `edition:2018`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 45 source lines; 3 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
