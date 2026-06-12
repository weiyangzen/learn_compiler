# Research: sources/rust/tests/ui/attributes/auxiliary/rustc_confusables_across_crate.rs

## Purpose
This compile-pass UI test exercises auxiliary crate behavior used by attribute UI tests in `sources/rust/tests/ui/attributes/auxiliary/rustc_confusables_across_crate.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `insert`, `pull`, `BTreeSet`, `impl BTreeSet`.
Attributes and feature gates: `feature`, `rustc_confusables`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to auxiliary crate/module consumed by neighboring UI tests, nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 11 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
