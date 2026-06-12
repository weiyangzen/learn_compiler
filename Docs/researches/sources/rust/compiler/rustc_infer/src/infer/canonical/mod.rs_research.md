# Research: sources/rust/compiler/rustc_infer/src/infer/canonical/mod.rs

## Purpose

This file organizes canonical inference support and provides the API for instantiating a canonical query input into a fresh inference context.

## Important APIs/Data Structures

The module re-exports `CanonicalExt` and `rustc_middle::infer::canonical::*`. It defines submodules `canonicalizer`, `instantiate`, and public `query_response`. Key methods are `InferCtxt::instantiate_canonical` and `InferCtxt::instantiate_canonical_var`.

## Control Flow

`instantiate_canonical` creates a local universe map: root content maps to the current universe and higher canonical universes allocate fresh universes. It then creates `CanonicalVarValues` by instantiating each canonical variable and applies those values to the canonical input. `instantiate_canonical_var` matches the `CanonicalVarKind` and creates inference vars or placeholders of the appropriate kind.

## Dependencies

The file depends on `IndexVec`, canonical types from `rustc_middle`, type folding APIs, `Span`, `TyCtxt`, `InferCtxt`, and `RegionVariableOrigin`.

## Integration Points

This is used when entering canonical queries, especially through `InferCtxtBuilder::build_with_canonical`-style flows. The returned variable values are later canonicalized into query responses.

## Risks

Universe mapping must preserve binder structure. Type variables with `sub_root` require raw subtype-unification links to earlier variables. Incorrect placeholder instantiation can break leak checking or solver soundness.

## Test/Build Signals

Signals come from canonical trait queries, placeholder/universe tests, next-solver compatibility, and query response instantiation paths that expect the returned `CanonicalVarValues` shape.
