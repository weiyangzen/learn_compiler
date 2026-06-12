# Research: sources/rust/tests/ui/async-await/in-trait/async-example-desugared-boxed-in-trait.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/async-example-desugared-boxed-in-trait.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `MyTrait`, `for`, `impl MyTrait for i32`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `manual `Future::poll` or polling helpers`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR method `foo` has an incompatible type for trait`.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 17 source lines; 1 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
