# Research: sources/rust/tests/ui/attributes/const-stability-on-macro.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/const-stability-on-macro.rs`. It enables `staged_api`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `foo`, `bar`.
Attributes and feature gates: `feature`, `stable`, `rustc_const_stable`, `rustc_const_unstable`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: `^ ERROR attribute cannot be used on macro defs`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 16 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 2 inline diagnostic markers.
