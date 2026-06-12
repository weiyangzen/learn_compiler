# Research: sources/rust/tests/ui/attributes/z-crate-attr/respect-existing-attrs.rs

## Purpose
This run-pass UI test exercises crate-attribute parsing and injection behavior in `sources/rust/tests/ui/attributes/z-crate-attr/respect-existing-attrs.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `crate_name`, `rustc_dummy`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-pass`, `compile-flags: -Zcrate-attr=feature(rustc_attrs)`.

## Integration Points
This file connects to standard rustc UI compile-test pipeline.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 9 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
