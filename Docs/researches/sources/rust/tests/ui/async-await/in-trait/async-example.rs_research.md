# Research: sources/rust/tests/ui/async-await/in-trait/async-example.rs

## Purpose
This check-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/async-example.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `bar`, `main`, `MyTrait`, `impl MyTrait for i32`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`, `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 32 source lines; 8 `async` tokens; 3 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
