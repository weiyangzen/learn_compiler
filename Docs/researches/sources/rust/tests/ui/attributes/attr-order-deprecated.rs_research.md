# Research: sources/rust/tests/ui/attributes/attr-order-deprecated.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attr-order-deprecated.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `deprecated`, `main`.
Attributes and feature gates: `deprecated`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ NOTE also specified here`, `^ ERROR multiple `deprecated` attributes`, `^ WARN use of deprecated function `deprecated`: AAA [deprecated]`, `| NOTE `#[warn(deprecated)]` on by default`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 11 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 4 inline diagnostic markers.
