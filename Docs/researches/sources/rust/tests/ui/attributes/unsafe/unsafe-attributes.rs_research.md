# Research: sources/rust/tests/ui/attributes/unsafe/unsafe-attributes.rs

## Purpose
This build-pass UI test exercises validation of unsafe attributes and their diagnostics in `sources/rust/tests/ui/attributes/unsafe/unsafe-attributes.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `a`, `b`, `main`, `VAR2`.
Attributes and feature gates: `unsafe`, `cfg_attr`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `build-pass`.

## Integration Points
This file connects to standard rustc UI compile-test pipeline.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 12 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
