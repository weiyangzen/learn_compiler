# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/db.rs

## Purpose

This file re-exports the database traits from lower-level rust-analyzer crates through the `hir` crate. Its purpose is to let callers depend only on `hir` while still naming the database traits required by definitions, macro expansion, and type analysis.

The module comment states that this breaks the abstraction boundary somewhat, but is needed at least for query-level LRU caching.

## Important APIs/Data Structures

The file defines no new data structures. It re-exports three database traits:

- `hir_def::db::DefDatabase`
- `hir_expand::db::ExpandDatabase`
- `hir_ty::db::HirDatabase`

These exports make lower-level salsa database capabilities visible from the high-level `hir::db` module.

## Control Flow

There is no runtime control flow. The file affects name resolution and public API shape at compile time through `pub use`.

## Dependencies

This module depends on `hir_def`, `hir_expand`, and `hir_ty`. Those dependencies are declared in `Cargo.toml`, and this file exposes their database traits to downstream code.

## Integration Points

The primary integration point is any consumer that imports `hir::db::HirDatabase`, `hir::db::DefDatabase`, or `hir::db::ExpandDatabase` instead of importing the underlying crates. Other files in `hir` commonly accept `&dyn HirDatabase`, and this re-export gives callers a stable facade path.

The LRU caching note indicates integration with salsa query configuration at the database trait level, where users may need concrete trait names to configure or bound database behavior.

## Risks

The main risk is API leakage. Re-exporting lower-level database traits makes clients aware of internals and can make later crate-boundary cleanup harder. Renames or trait restructuring in `hir_def`, `hir_expand`, or `hir_ty` are directly visible through this file.

Because the file is only re-exports, behavioral risk is low, but compatibility risk is high if public consumers rely on these paths.

## Test/Build Signals

There are no tests in this file. Compilation is the main validation signal: if any re-exported trait path changes or dependencies are removed, this module fails to compile. Downstream crates importing these paths also serve as integration tests.
