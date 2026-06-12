# Research: sources/rust/compiler/rustc_metadata/src/foreign_modules.rs

## Purpose

This query provider collects all local `extern` blocks into `ForeignModule` metadata, including empty foreign modules.

## Important APIs/data structures

`collect(tcx, LocalCrate)` returns an `FxIndexMap<DefId, ForeignModule>`. Each `ForeignModule` stores its own `def_id`, ABI, and child foreign item `DefId`s.

## Control flow

The function iterates `tcx.hir_free_items()`, filters to `DefKind::ForeignMod`, fetches the HIR item, and if it is `ItemKind::ForeignMod`, collects all foreign item owner ids. It inserts each module by its local `DefId`.

## Dependencies

The module uses HIR item APIs, `DefKind`, `DefId`, `LocalCrate`, `TyCtxt`, `FxIndexMap`, and `rustc_session::cstore::ForeignModule`.

## Integration points

`native_libs::collect` consumes `tcx.foreign_modules(LOCAL_CRATE)` to process `#[link]` attributes and raw-dylib imports. Encoded metadata also needs foreign module information for downstream crates.

## Risks

Skipping empty foreign modules would lose module-level link attributes, so the explicit empty-module behavior is important. The function assumes `DefKind::ForeignMod` lines up with `ItemKind::ForeignMod`.

## Test/build signals

Tests should cover `extern` blocks with and without items, different ABIs, and `#[link]` attributes. `cargo check -p rustc_metadata` catches HIR API drift.
