# Research: sources/rust/tests/ui/attributes/used_with_arg_no_mangle.rs

## Purpose
This check-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/used_with_arg_no_mangle.rs`. It enables `used_with_arg`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `GLOB`.
Attributes and feature gates: `feature`, `used`, `no_mangle`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 9 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
