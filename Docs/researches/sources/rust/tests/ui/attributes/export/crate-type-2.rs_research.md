# Research: sources/rust/tests/ui/attributes/export/crate-type-2.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/export/crate-type-2.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR `sdylib` crate type is unstable`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `compile-flags: --crate-type=sdylib`.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 2 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
