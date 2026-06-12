# Research: sources/rust/tests/ui/attributes/attrs-with-no-formal-in-generics-3.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attrs-with-no-formal-in-generics-3.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `hof_lt`, `main`, `RefIntPair`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR trailing attribute after generic parameter`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 12 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
