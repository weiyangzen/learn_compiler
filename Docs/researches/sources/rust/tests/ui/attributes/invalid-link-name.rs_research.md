# Research: sources/rust/tests/ui/attributes/invalid-link-name.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/invalid-link-name.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `empty`, `this_is_fine`, `bar`, `empty_null`, `trailing_null`, `leading_null`, `middle_null`.
Attributes and feature gates: `crate_type`, `link`, `link_name`, `export_name`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `^ ERROR link name must not be empty`, `^ ERROR link name may not contain null characters`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 54 source lines; 0 `async` tokens; 0 `.await` tokens; 14 attribute lines; 10 inline diagnostic markers.
