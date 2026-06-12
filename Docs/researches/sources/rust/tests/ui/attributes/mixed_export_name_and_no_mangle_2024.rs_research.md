# Research: sources/rust/tests/ui/attributes/mixed_export_name_and_no_mangle_2024.rs

## Purpose
This check-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/mixed_export_name_and_no_mangle_2024.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `bak`, `main`.
Attributes and feature gates: `warn`, `unsafe`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `^ WARN `#[unsafe(no_mangle)]` attribute may not be used in combination with `#[unsafe(export_name)]` [unused_attributes]`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-rustfix`, `check-pass`, `edition:2024`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 5 attribute lines; 2 inline diagnostic markers.
