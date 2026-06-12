# Research: sources/rust/tests/ui/async-await/dyn/works.rs

## Purpose
This known-bug UI test exercises dynamic dispatch and object/pointer behavior around async futures in `sources/rust/tests/ui/async-await/dyn/works.rs`. It enables `async_fn_in_dyn_trait`.

## Important APIs/Data Structures
Named items and implementation surfaces: `async_dispatch`, `main`, `AsyncTrait`, `str`, `impl AsyncTrait for &'static str`, `impl Future<Output = ()>>>`.
Attributes and feature gates: `allow`, `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::pin::Pin`, `std::future::Future`, `block_on`.
Compile-test directives: `aux-build:block-on.rs`, `edition: 2021`, `known-bug: #133119`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 30 source lines; 3 `async` tokens; 1 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
