# Research: sources/rust/tests/ui/async-await/recursive-async-auto-trait-overflow-only-parent-args.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/recursive-async-auto-trait-overflow-only-parent-args.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `process`, `require_send`, `main`, `impl Send)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2024`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout.

## Test/Build Signals
Signals visible from the source: 17 source lines; 1 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
