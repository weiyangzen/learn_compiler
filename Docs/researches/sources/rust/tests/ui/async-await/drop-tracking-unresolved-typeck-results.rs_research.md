# Research: sources/rust/tests/ui/async-await/drop-tracking-unresolved-typeck-results.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/drop-tracking-unresolved-typeck-results.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `send`, `poll_next`, `call_once`, `call_mut`, `poll`, `main`, `Empty`, `Map`, `FuturesOrdered`, `Buffered`, `Next`, `Stream`; plus 6 more.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::*`, `std::marker::PhantomData`, `std::pin::Pin`, `std::task::*`.
Compile-test directives: `incremental`, `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`, `[assumptions] check-pass`, `[no_assumptions] known-bug: #110338`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 105 source lines; 1 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
