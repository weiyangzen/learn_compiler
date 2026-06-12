# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/lib.rs

## Purpose

This file is the crate root for rust-analyzer's `ide` crate. It declares feature modules, re-exports public IDE API types, owns the `AnalysisHost` and `Analysis` entry points, and bridges editor-facing requests to internal feature implementations.

## Important APIs/Data Structures

- `AnalysisHost` owns a mutable `RootDatabase` and applies `ChangeWithProcMacros`.
- `Analysis` is a snapshot API for queries over a cloned database.
- `Cancellable<T>` standardizes query cancellation results.
- `RangeInfo<T>` wraps an analysis result with a source range.
- Public re-exports expose inlay hints, assists, completion, diagnostics, navigation, hover, syntax highlighting, source changes, and core database/file types.
- Methods such as `inlay_hints`, `join_lines`, `interpret_function`, `parse`, `file_text`, and navigation/hover methods delegate to feature modules.

## Control Flow

The crate declares internal modules at the top, then re-exports the stable API surface. `AnalysisHost` creates and mutates the root database, including LRU tuning, cancellation, garbage collection, and raw database access. `Analysis` methods wrap database queries with `with_db`, parse editioned files where needed, and delegate to the corresponding module.

For the listed neighboring files, `Analysis::interpret_function` calls `interpret::interpret`, `Analysis::join_lines` calls `join_lines::join_lines`, and `Analysis::inlay_hints` plus `inlay_hints_resolve` call the inlay hint module. `from_single_file` creates a minimal host/crate graph for standalone analysis, while `from_ra_fixture` creates analyses for embedded fixture strings.

## Dependencies

This file ties together most IDE-layer crates: `hir`, `ide_db`, `ide_assists`, `ide_completion`, `ide_diagnostics`, `ide_ssr`, `syntax`, `span`, `triomphe`, and many local modules. It relies on Salsa cancellation and durability through `RootDatabase`.

## Integration Points

`lib.rs` is the public surface consumed by rust-analyzer server code and tests. It re-exports `InlayHintsConfig`, `InlayHint`, `JoinLinesConfig`, `FilePosition`, `FileRange`, and many other types so callers do not need to import internal modules. It also provides the fixture-analysis hook used by `inlay_hints/ra_fixture.rs`.

## Risks

Because this file defines the IDE API surface, changes can break downstream consumers even when internal behavior is correct. Database cancellation and garbage collection paths use synthetic writes and an unsafe HIR garbage collection call, so ordering and query invalidation assumptions matter. Public re-export churn can be a compatibility risk.

## Test/Build Signals

There are no focused tests in this file, but nearly every IDE feature test exercises methods routed through `Analysis`. Build failures here usually indicate module visibility, re-export, or API signature drift. The `RangeInfo` derive and fixture helpers also provide compile-time checks for upmapping support.
