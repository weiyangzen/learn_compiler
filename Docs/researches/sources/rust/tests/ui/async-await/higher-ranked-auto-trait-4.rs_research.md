# Research: sources/rust/tests/ui/async-await/higher-ranked-auto-trait-4.rs

## Purpose
This check-pass UI test exercises higher-ranked lifetimes, normalization, and auto-trait reasoning for async futures in `sources/rust/tests/ui/async-await/higher-ranked-auto-trait-4.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `evil_function`, `fails_to_compile`, `main`, `BoringTrait`, `TraitWithAssocType`, `Assoc`, `impl Future<Output = Result<(), T::Assoc>>`, `impl std::future::Future<Output = ()> + Send`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`, `[assumptions] check-pass`, `[no_assumptions] known-bug: #110338`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 34 source lines; 2 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
