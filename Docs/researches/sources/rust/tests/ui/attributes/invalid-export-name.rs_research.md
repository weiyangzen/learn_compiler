# Research: sources/rust/tests/ui/attributes/invalid-export-name.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/invalid-export-name.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `has_null_byte`, `null_terminated`, `empty_null`, `empty`, `empty_newline`.
Attributes and feature gates: `crate_type`, `export_name`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR `export_name` may not contain null characters`, `^ ERROR `export_name` may not be empty`, `^^ ERROR `export_name` may not be empty`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 22 source lines; 0 `async` tokens; 0 `.await` tokens; 6 attribute lines; 5 inline diagnostic markers.
