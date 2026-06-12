# Research: sources/rust/tests/ui/attributes/rustc_skip_during_method_dispatch.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/rustc_skip_during_method_dispatch.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `NotAList`, `AlsoNotAList`, `Argless`, `Duplicate`, `Unexpected`, `KeyValue`, `String`, `OK`, `impl OK for ()`.
Attributes and feature gates: `feature`, `rustc_skip_during_method_dispatch`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: malformed `rustc_skip_during_method_dispatch` attribute input [E0539]`, `^ ERROR: malformed `rustc_skip_during_method_dispatch` attribute input`, `^ ERROR: attribute cannot be used on`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 38 source lines; 0 `async` tokens; 0 `.await` tokens; 10 attribute lines; 8 inline diagnostic markers.
