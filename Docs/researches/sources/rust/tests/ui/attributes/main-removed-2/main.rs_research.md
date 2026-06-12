# Research: sources/rust/tests/ui/attributes/main-removed-2/main.rs

## Purpose
This run-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/main-removed-2/main.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `main`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `tokyo::main`.
Compile-test directives: `run-pass`, `proc-macro: tokyo.rs`, `compile-flags:--extern tokyo`, `edition:2021`, `ignore-backends: gcc`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 12 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
