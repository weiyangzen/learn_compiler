# Research: sources/rust/tests/ui/async-await/dyn/wrong-size.rs

## Purpose
This known-bug UI test exercises dynamic dispatch and object/pointer behavior around async futures in `sources/rust/tests/ui/async-await/dyn/wrong-size.rs`. It enables `async_fn_in_dyn_trait`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_dispatch`, `main`, `AsyncTrait`, `str`, `impl AsyncTrait for &'static str`, `impl Future<Output = ()>`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition: 2021`, `known-bug: #133119`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 23 source lines; 2 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
