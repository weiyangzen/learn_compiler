# Research: sources/rust/tests/ui/async-await/return-type-notation/issue-110963-early.rs

## Purpose
This check-pass UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/issue-110963-early.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `check`, `do_health_check_par`, `log_health_check_failure`, `main`, `spawn`, `poll`, `JoinHandle`, `HealthCheck`, `Output`, `impl Future for JoinHandle`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::pin::Pin`, `std::task::{Context, Poll}`.
Compile-test directives: `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`, `[assumptions] check-pass`, `[no_assumptions] known-bug: #110338`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 50 source lines; 4 `async` tokens; 2 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
