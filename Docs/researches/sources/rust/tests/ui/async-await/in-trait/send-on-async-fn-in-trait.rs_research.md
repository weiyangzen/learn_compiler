# Research: sources/rust/tests/ui/async-await/in-trait/send-on-async-fn-in-trait.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/send-on-async-fn-in-trait.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `test`, `test2`, `bar`, `needs_send`, `main`, `Foo`, `impl Send)`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR `impl Future<Output = ()>` cannot be sent between threads safely`, `^ ERROR `impl Future<Output = i32>` cannot be sent between threads safely`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-rustfix`, `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 2 inline diagnostic markers.
