# Research: sources/rust/tests/ui/async-await/higher-ranked-auto-trait-13.rs

## Purpose
This known-bug UI test exercises higher-ranked lifetimes, normalization, and auto-trait reasoning for async futures in `sources/rust/tests/ui/async-await/higher-ranked-auto-trait-13.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `callable`, `get`, `async_method`, `assert_send`, `my_send_async_method`, `dummy`, `main`, `List`, `GetterImpl`, `ConstructableImpl`, `StructWithLifetime`, `Callable`; plus 5 more.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::marker::PhantomData`.
Compile-test directives: `edition: 2021`, `revisions: assumptions no_assumptions`, `[assumptions] compile-flags: -Zhigher-ranked-assumptions`, `[assumptions] known-bug: unknown`, `[no_assumptions] known-bug: #110338`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 68 source lines; 3 `async` tokens; 1 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
