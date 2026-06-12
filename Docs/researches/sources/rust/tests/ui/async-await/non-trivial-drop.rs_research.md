# Research: sources/rust/tests/ui/async-await/non-trivial-drop.rs

## Purpose
This build-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/non-trivial-drop.rs`. It enables `coroutines`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `foo`, `drop`, `NonCopy`, `NonCopy2`, `Config`, `impl Drop for NonCopy`, `impl Drop for NonCopy2`.
Attributes and feature gates: `feature`, `coroutine`, `derive`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `build-pass`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 35 source lines; 0 `async` tokens; 0 `.await` tokens; 5 attribute lines; 0 inline diagnostic markers.
