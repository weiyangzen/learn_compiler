# Research: sources/rust/compiler/rustc_transmute/src/maybe_transmutable/query_context.rs

## Purpose
This file defines the context abstraction needed by transmutability queries so the core algorithm can run both in tests and inside rustc.

## Important APIs/Data Structures
`QueryContext` has associated types `Def`, `Region`, and `Type`, each constrained by the layout traits. The test module defines `UltraMinimal` and a simple safety-invariant `Def` enum.

## Control Flow
Test code instantiates `UltraMinimal` with phantom region/type parameters. With `feature = "rustc"`, `TyCtxt<'tcx>` implements `QueryContext` using rustc layout definitions, regions, and types.

## Dependencies
The file depends on `crate::layout` traits. The rustc implementation depends on `rustc_middle::ty::{Region, Ty, TyCtxt}`.

## Integration Points
`MaybeTransmutableQuery` is generic over `QueryContext`, so this file is the adapter between pure algorithm tests and compiler type data.

## Risks
Associated type mismatches can make returned `Condition` values unusable by callers. The test context is intentionally minimal and does not exercise rustc-specific lifetime or type behavior.

## Test/Build Signals
All standalone transmute unit tests use `UltraMinimal`. Rustc feature builds validate the `TyCtxt` implementation.
