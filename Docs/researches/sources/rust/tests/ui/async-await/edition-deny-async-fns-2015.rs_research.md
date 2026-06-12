# Research: sources/rust/tests/ui/async-await/edition-deny-async-fns-2015.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/edition-deny-async-fns-2015.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `baz`, `async_baz`, `bar`, `main`, `Foo`, `Bar`, `accept_item`, `impl Foo`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `macros or macro expansion`.
Inline diagnostics/signals: `ERROR `async fn` is not permitted in Rust 2015`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2015`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 37 source lines; 18 `async` tokens; 0 `.await` tokens; 0 attribute lines; 9 inline diagnostic markers.
