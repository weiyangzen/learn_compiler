# Research: sources/rust/tests/ui/async-await/in-trait/async-example-desugared-manual.rs

## Purpose
This check-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/async-example-desugared-manual.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `poll`, `main`, `MyFuture`, `MyTrait`, `in`, `method`, `Output`, `impl Future for MyFuture`, `impl MyTrait for u32`.
Attributes and feature gates: `allow`, `warn`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ WARN impl trait in impl method signature does not match trait method signature`.

## Dependencies
Imports and external crates: `std::future::Future`, `std::task::Poll`.
Compile-test directives: `edition: 2021`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 28 source lines; 1 `async` tokens; 0 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
