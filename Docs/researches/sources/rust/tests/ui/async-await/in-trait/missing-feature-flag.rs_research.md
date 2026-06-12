# Research: sources/rust/tests/ui/async-await/in-trait/missing-feature-flag.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/missing-feature-flag.rs`. It enables `min_specialization`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `MyStruct`, `MyTrait`, `items`, `str`, `impl MyTrait<T> for MyStruct`, `impl MyTrait<i32> for MyStruct`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: not all trait items implemented, missing: `foo` [E0046]`, `^ ERROR: `foo` specializes an item from a parent `impl`, but that item is not marked `default` [E0520]`, `| ERROR: mismatched types [E0308]`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 20 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 3 inline diagnostic markers.
