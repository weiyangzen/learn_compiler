# Research: sources/rust/tests/ui/attributes/auxiliary/used_pre_main_constructor.rs

## Purpose
This compile-pass UI test exercises auxiliary crate behavior used by attribute UI tests in `sources/rust/tests/ui/attributes/auxiliary/used_pre_main_constructor.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `constructor`, `CONSTRUCTOR`.
Attributes and feature gates: `crate_type`, `cfg_attr`, `used`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `no-prefer-dynamic explicitly test with crates that are built as an archive`.

## Integration Points
This file connects to auxiliary crate/module consumed by neighboring UI tests.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 35 source lines; 0 `async` tokens; 0 `.await` tokens; 6 attribute lines; 0 inline diagnostic markers.
