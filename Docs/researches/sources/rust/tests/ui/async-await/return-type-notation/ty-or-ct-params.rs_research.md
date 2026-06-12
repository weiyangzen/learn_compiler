# Research: sources/rust/tests/ui/async-await/return-type-notation/ty-or-ct-params.rs

## Purpose
This diagnostic UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/ty-or-ct-params.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `baz`, `test`, `main`, `Foo`, `notation`, `parameters`, `N`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `generic/lifetime constraints`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR return type notation is not allowed for functions that have const parameters`, `| ERROR return type notation is not allowed for functions that have type parameters`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 2 inline diagnostic markers.
