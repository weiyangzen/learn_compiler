# Research: sources/rust/compiler/rustc_metadata/src/eii.rs

## Purpose

This module collects EII declarations and implementations from the local crate into a metadata-friendly map keyed by associated foreign item `DefId`.

## Important APIs/data structures

`EiiMapEncodedKeyValue` is the flattened encoded representation. `EiiMap` maps a foreign item `DefId` to its `EiiDecl` and an index map of implementation `DefId` to `EiiImpl`.

`collect(tcx, LocalCrate)` is the query provider collecting local EII data.

## Control flow

The collector iterates over HIR crate items flagged as EII-related. For each `EiiImpls` attribute it resolves the corresponding declaration either through a macro definition's `EiiDeclaration`, a known declaration, or skips error resolutions. It inserts implementations under the declaration's foreign item. It also records standalone declarations with empty implementation maps.

## Dependencies

The module uses `rustc_hir::attrs::{EiiDecl, EiiImpl, EiiImplResolution}`, `find_attr!`, `DefId`, `LocalCrate`, `TyCtxt`, and `FxIndexMap`.

## Integration points

The collected map is encoded into crate metadata and later used by downstream crates or final crate checks to validate implementation cardinality.

## Risks

The code expects at most one implementation but stores all to allow later diagnostics. Macro resolutions without an `EiiDeclaration` trigger delayed bugs and are skipped. The FIXME notes that extern target data remains in encoded declarations.

## Test/build signals

Builds involving EII declarations/implementations exercise this provider. Focused metadata encoding tests should verify declarations with zero, one, and multiple implementations.
