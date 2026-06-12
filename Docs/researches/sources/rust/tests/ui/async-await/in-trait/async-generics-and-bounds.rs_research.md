# Research: sources/rust/tests/ui/async-await/in-trait/async-generics-and-bounds.rs

## Purpose
This known-bug UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/async-generics-and-bounds.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `MyTrait`, `impl MyTrait<T, U> for (T, U)`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::fmt::Debug`, `std::hash::Hash`.
Compile-test directives: `known-bug: #130935`, `edition: 2021`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 17 source lines; 2 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
