# Research: sources/rust/tests/ui/async-await/in-trait/missing-send-bound.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/missing-send-bound.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `test`, `test2`, `assert_is_send`, `main`, `Foo`, `impl Send)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR future cannot be sent between threads safely`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 19 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
