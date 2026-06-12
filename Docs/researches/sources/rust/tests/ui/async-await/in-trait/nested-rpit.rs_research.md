# Research: sources/rust/tests/ui/async-await/in-trait/nested-rpit.rs

## Purpose
This check-pass UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/nested-rpit.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `lock_all_entries`, `main`, `Guard`, `Lockable`.
Attributes and feature gates: `allow`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `trait implementations`, `generic/lifetime constraints`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`, `std::marker::PhantomData`.
Compile-test directives: `edition: 2021`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 14 source lines; 1 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
