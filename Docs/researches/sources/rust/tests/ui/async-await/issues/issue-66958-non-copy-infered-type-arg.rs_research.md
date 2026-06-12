# Research: sources/rust/tests/ui/async-await/issues/issue-66958-non-copy-infered-type-arg.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-66958-non-copy-infered-type-arg.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `partial`, `full`, `crash`, `main`, `Ia`, `impl Ia<S>`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`.
Inline diagnostics/signals: `ERROR use of partially moved value: `self``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 15 source lines; 1 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
