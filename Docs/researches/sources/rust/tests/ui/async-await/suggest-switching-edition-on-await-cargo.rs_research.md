# Research: sources/rust/tests/ui/async-await/suggest-switching-edition-on-await-cargo.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/suggest-switching-edition-on-await-cargo.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `await_on_struct_missing`, `await_on_struct_similar`, `await_on_63533`, `await_on_apit`, `S`, `impl Future<Output = ()>)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR no field `await` on type`, `| NOTE unknown field`, `| NOTE to `.await` a `Future`, switch to Rust 2018`, `| HELP set `edition = "2024"` in `Cargo.toml``, `| NOTE for more on editions, read https://doc.rust-lang.org/edition-guide`, `| HELP a field with a similar name exists`.

## Dependencies
Imports and external crates: `std::pin::Pin`, `std::future::Future`.
Compile-test directives: `edition:2015`, `rustc-env:CARGO_CRATE_NAME=foo`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 50 source lines; 0 `async` tokens; 8 `.await` tokens; 0 attribute lines; 21 inline diagnostic markers.
