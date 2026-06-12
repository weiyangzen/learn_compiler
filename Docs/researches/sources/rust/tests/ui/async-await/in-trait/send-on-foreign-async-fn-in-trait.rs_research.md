# Research: sources/rust/tests/ui/async-await/in-trait/send-on-foreign-async-fn-in-trait.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/send-on-foreign-async-fn-in-trait.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `needs_send`, `main`, `impl Send)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR `impl Future<Output = ()>` cannot be sent between threads safely`.

## Dependencies
Imports and external crates: `foreign_async_fn::Foo`, `foreign_async_fn`.
Compile-test directives: `aux-build:foreign-async-fn.rs`, `edition:2021`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 13 source lines; 1 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
