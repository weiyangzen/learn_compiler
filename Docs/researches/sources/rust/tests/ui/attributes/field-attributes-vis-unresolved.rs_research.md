# Research: sources/rust/tests/ui/attributes/field-attributes-vis-unresolved.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/field-attributes-vis-unresolved.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `S`, `Z`.
Attributes and feature gates: `rustfmt::skip`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `ERROR cannot find`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2015`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 26 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 2 inline diagnostic markers.
