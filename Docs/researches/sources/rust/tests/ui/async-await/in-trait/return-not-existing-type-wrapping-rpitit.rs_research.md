# Research: sources/rust/tests/ui/async-await/in-trait/return-not-existing-type-wrapping-rpitit.rs

## Purpose
This diagnostic UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/return-not-existing-type-wrapping-rpitit.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `main`, `Wrapper`, `Foo`, `impl Foo for ()`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: cannot find type `Missing` in this scope [E0425]`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
