# Research: sources/rust/tests/ui/async-await/in-trait/return-not-existing-pair.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/return-not-existing-pair.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `MyTrait`, `impl MyTrait<T> for U`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: cannot find type `ConnImpl` in this scope [E0425]`, `^ ERROR: implicit elided lifetime not allowed here [E0726]`, `^ ERROR: mismatched types [E0308]`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 15 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 3 inline diagnostic markers.
