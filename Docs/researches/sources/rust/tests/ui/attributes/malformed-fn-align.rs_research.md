# Research: sources/rust/tests/ui/attributes/malformed-fn-align.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/malformed-fn-align.rs`. It enables `rustc_attrs, fn_align`.

## Important APIs/Data Structures
Named items and implementation surfaces: `myfun1`, `myfun2`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `S1`, `MyTrait`; plus 1 more.
Attributes and feature gates: `feature`, `crate_type`, `rustc_align`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: `compile-time constants or const generics`.
Inline diagnostics/signals: `ERROR malformed `rustc_align` attribute input`, `ERROR invalid alignment value: not an unsuffixed integer`, `ERROR invalid alignment value: not a power of two`, `ERROR `#[repr(align(...))]` is not supported on functions`, `ERROR expected a literal (`1u8`, `1.0f32`, `"string"`, etc.) here, found`, `ERROR invalid alignment value: not an unsuffixed integer [E0589]`, `^ ERROR suffixed literals are not allowed in attributes`, `ERROR attribute cannot be used on`.

## Dependencies
Imports and external crates: `::std::iter`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 54 source lines; 0 `async` tokens; 0 `.await` tokens; 19 attribute lines; 15 inline diagnostic markers.
