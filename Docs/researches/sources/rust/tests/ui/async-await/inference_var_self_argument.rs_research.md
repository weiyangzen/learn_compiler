# Research: sources/rust/tests/ui/async-await/inference_var_self_argument.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/inference_var_self_argument.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `Foo`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: `Foo` is not dyn compatible`, `| ERROR invalid `self` parameter type: `&dyn Foo``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 12 source lines; 1 `async` tokens; 0 `.await` tokens; 0 attribute lines; 2 inline diagnostic markers.
