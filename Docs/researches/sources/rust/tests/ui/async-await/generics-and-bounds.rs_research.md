# Research: sources/rust/tests/ui/async-await/generics-and-bounds.rs

## Purpose
This check-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/generics-and-bounds.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `simple_generic`, `foo`, `call_generic_bound`, `call_where_clause`, `call_impl_trait`, `call_with_ref`, `async_fn_with_same_generic_params_unifies`, `simple_generic_block`, `call_generic_bound_block`, `call_where_clause_block`, `call_impl_trait_block`, `call_with_ref_block`; plus 9 more.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `async blocks or closures`, `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::future::Future`.
Compile-test directives: `build-pass (FIXME(62277): could be check-pass?)`, `edition:2018`, `compile-flags: --crate-type lib`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface.

## Test/Build Signals
Signals visible from the source: 88 source lines; 10 `async` tokens; 0 `.await` tokens; 0 attribute lines; 0 inline diagnostic markers.
