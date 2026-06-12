# Research: sources/rust/tests/ui/async-await/in-trait/auxiliary/foreign-async-fn.rs

## Purpose
This compile-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/auxiliary/foreign-async-fn.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `test`, `Foo`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`.

## Integration Points
This file connects to auxiliary crate/module consumed by neighboring UI tests, edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 5 source lines; 1 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
