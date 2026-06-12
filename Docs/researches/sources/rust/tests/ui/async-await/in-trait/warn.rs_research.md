# Research: sources/rust/tests/ui/async-await/in-trait/warn.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/warn.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `not_send`, `main`, `Foo`, `FooUnreachable`, `FooCrate`.
Attributes and feature gates: `deny`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`.
Inline diagnostics/signals: `^ ERROR use of `async fn` in public traits is discouraged`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 22 source lines; 4 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
