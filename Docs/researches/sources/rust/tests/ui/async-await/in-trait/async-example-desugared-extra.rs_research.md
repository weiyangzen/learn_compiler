# Research: sources/rust/tests/ui/async-await/in-trait/async-example-desugared-extra.rs

## Purpose
This check-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/async-example-desugared-extra.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `poll`, `main`, `MyFuture`, `MyTrait`, `Output`, `impl Future for MyFuture`, `impl MyTrait for i32`, `impl Future<Output = i32> + Clone`.
Attributes and feature gates: `allow`, `derive`, `expect`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`, `std::task::Poll`.
Compile-test directives: `check-pass`, `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 33 source lines; 1 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
