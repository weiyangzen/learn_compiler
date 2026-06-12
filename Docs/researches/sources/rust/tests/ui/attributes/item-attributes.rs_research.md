# Research: sources/rust/tests/ui/attributes/item-attributes.rs

## Purpose
This check-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/item-attributes.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `g`, `rust_get_test_int`, `test_fn_inner`, `main`, `T`, `X`.
Attributes and feature gates: `feature`, `rustc_dummy`, `str`, `char`, `isize`, `usize`, `mach_int`, `float`, `mach_float`, `nil`, `bool`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 174 source lines; 0 `async` tokens; 0 `.await` tokens; 57 attribute lines; 0 inline diagnostic markers.
