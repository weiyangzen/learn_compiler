# Research: sources/rust/tests/ui/attributes/attr-on-mac-call.rs

## Purpose
This check-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attr-on-mac-call.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `warn`, `export_name`, `unsafe`, `track_caller`, `used`, `target_feature`, `deprecated`, `inline`, `link_name`, `link_section`, `link_ordinal`, `non_exhaustive`; plus 10 more.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ WARN attribute cannot be used on macro calls`, `| WARN previously accepted`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 73 source lines; 0 `async` tokens; 0 `.await` tokens; 23 attribute lines; 44 inline diagnostic markers.
