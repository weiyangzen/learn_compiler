# Research: sources/rust/tests/ui/async-await/return-type-notation/rtn-implied-in-supertrait.rs

## Purpose
This check-pass UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/rtn-implied-in-supertrait.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `spawn`, `bar`, `foobar`, `main`, `JoinHandle`, `Foo`, `SendFoo`, `impl Future<Output = T>) -> JoinHandle<T>`, `impl SendFoo) -> JoinHandle<i32>`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, ``.await` suspension points`, `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `edition:2021`, `check-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 27 source lines; 2 `async` tokens; 1 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
