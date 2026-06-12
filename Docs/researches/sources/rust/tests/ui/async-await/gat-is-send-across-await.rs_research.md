# Research: sources/rust/tests/ui/async-await/gat-is-send-across-await.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/gat-is-send-across-await.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `as_gat`, `a`, `main`, `G`, `Gat`, `impl G)`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2018`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 23 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
