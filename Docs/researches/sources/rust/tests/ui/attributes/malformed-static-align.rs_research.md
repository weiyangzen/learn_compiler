# Research: sources/rust/tests/ui/attributes/malformed-static-align.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/malformed-static-align.rs`. It enables `static_align`.

## Important APIs/Data Structures
Named items and implementation surfaces: `Struct1`, `S1`, `S2`, `S3`, `static`.
Attributes and feature gates: `feature`, `crate_type`, `rustc_align_static`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `ERROR malformed `rustc_align_static` attribute input`, `ERROR invalid alignment value: not an unsuffixed integer`, `ERROR invalid alignment value: not a power of two`, `ERROR `#[repr(align(...))]` is not supported on static`, `ERROR `#[rustc_align_static]` attribute cannot be used on structs`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 7 attribute lines; 5 inline diagnostic markers.
