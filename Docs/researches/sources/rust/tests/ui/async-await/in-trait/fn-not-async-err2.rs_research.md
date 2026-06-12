# Research: sources/rust/tests/ui/async-await/in-trait/fn-not-async-err2.rs

## Purpose
This check-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/fn-not-async-err2.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `MyTrait`, `impl MyTrait for i32`, `impl Future<Output = i32>`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition: 2021`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 16 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
