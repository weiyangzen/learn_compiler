# Research: sources/rust/tests/ui/async-await/in-trait/dont-project-to-specializable-projection.rs

## Purpose
This known-bug UI test exercises async functions in traits and their desugared return-position future behavior in `sources/rust/tests/ui/async-await/in-trait/dont-project-to-specializable-projection.rs`. It enables `min_specialization`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `async_main`, `indirection`, `main`, `MyStruct`, `MyTrait`, `coercion`, `str`, `impl MyTrait<T> for MyStruct`, `impl MyTrait<i32> for MyStruct`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `manual `Future::poll` or polling helpers`, `trait implementations`, `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::pin::{pin, Pin}`, `std::task::*`.
Compile-test directives: `ignore-backends: gcc`, `edition: 2021`, `known-bug: #108309`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 54 source lines; 5 `async` tokens; 3 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
