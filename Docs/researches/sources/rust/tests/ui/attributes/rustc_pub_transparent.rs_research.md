# Research: sources/rust/tests/ui/attributes/rustc_pub_transparent.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/rustc_pub_transparent.rs`. It enables `rustc_attrs, transparent_unions`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `S`, `S1`, `S2`.
Attributes and feature gates: `feature`, `rustc_pub_transparent`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`.
Inline diagnostics/signals: `ERROR attribute should be applied to `#[repr(transparent)]` types`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 25 source lines; 0 `async` tokens; 0 `.await` tokens; 8 attribute lines; 2 inline diagnostic markers.
