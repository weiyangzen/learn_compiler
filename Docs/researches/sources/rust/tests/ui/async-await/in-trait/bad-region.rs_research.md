# Research: sources/rust/tests/ui/async-await/in-trait/bad-region.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/bad-region.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `transmit`, `main`, `Radio`, `impl BleRadio for Radio`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR implicit elided lifetime not allowed here`.

## Dependencies
Imports and external crates: `jewel::BleRadio`, `bad_region as jewel`.
Compile-test directives: `aux-build:bad-region.rs`, `edition:2021`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 17 source lines; 1 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
