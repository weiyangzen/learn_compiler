# Research: sources/rust/tests/ui/async-await/mutually-recursive-async-impl-trait-type.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/mutually-recursive-async-impl-trait-type.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `rec_1`, `rec_2`, `main`, `does`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`.
Inline diagnostics/signals: `ERROR recursion in an async fn`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`, `ignore-parallel-frontend  query cycle`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 13 source lines; 4 `async` tokens; 2 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
