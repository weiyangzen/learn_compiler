# Research: sources/rust/tests/ui/async-await/higher-ranked-auto-trait-3.rs

## Purpose
This check-pass UI test exercises higher-ranked lifetimes, normalization, and auto-trait reasoning for async futures in `sources/rust/tests/ui/async-await/higher-ranked-auto-trait-3.rs`. It enables `impl_trait_in_assoc_type`.

## Important APIs/Data Structures
Named items and implementation surfaces: `get_iter`, `call_1`, `call_2`, `main`, `UseIter`, `FutureIterator`, `IterCaller`, `Iterator`, `Future`, `Future1`, `Future2`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `check-pass`, `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 71 source lines; 2 `async` tokens; 2 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
