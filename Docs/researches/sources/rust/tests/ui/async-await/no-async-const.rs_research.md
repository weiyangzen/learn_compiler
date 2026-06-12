# Research: sources/rust/tests/ui/async-await/no-async-const.rs

## Purpose
This diagnostic UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/no-async-const.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `x`, `lib`, `fn`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR expected one of `extern`, `fn`, `safe`, or `unsafe`, found keyword `const``, `| ERROR functions cannot be both `const` and `async``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`, `compile-flags: --crate-type lib`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 6 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 2 inline diagnostic markers.
