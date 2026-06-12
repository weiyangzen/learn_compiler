# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/mod.rs

## Purpose

`query/mod.rs` is the root of rustc_trait_selection's experimental canonical trait query interface. It documents that these methods are based on canonicalization and declares the submodules that implement or re-export query behavior.

## Important APIs/Data Structures

- Public submodules:
  - `dropck_outlives`
  - `evaluate_obligation`
  - `method_autoderef`
  - `normalize`
  - `type_op`
- Re-export:
  - `pub use rustc_middle::traits::query::*`

## Control Flow

The module has no runtime control flow. It establishes module visibility and provides a public facade over rustc-middle trait query types plus local query implementations.

## Dependencies

- Depends on `rustc_middle::traits::query` for shared query type definitions.
- Local submodules provide dropck, evaluation, normalization, autoderef re-exports, and NLL type-op support.

## Integration Points

- Used by surrounding trait-selection code as the namespace for canonical query helpers.
- The doc comment points to query providers in `rustc_traits`, so this module is part of the cross-crate interface between query definitions, providers, and consumers.
- `type_op` is the main integration point for MIR borrowck/NLL type operations.

## Risks

- Broad re-exporting can hide ownership of a type; changes in rustc-middle query definitions can break downstream users through this facade.
- Since provider implementations live elsewhere, keeping docs and module declarations aligned with actual providers matters for maintainability.

## Test/Build Signals

- Build errors from missing modules or changed rustc-middle query names are the direct signal.
- Trait query provider tests indirectly validate that this public module tree exposes the expected APIs.
