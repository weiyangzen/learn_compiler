# Research: sources/rust/compiler/rustc_metadata/src/locator.rs

## Purpose

`locator.rs` finds candidate crate artifacts on disk, extracts metadata from rlibs, rmetas, dylibs, and sdylib interfaces, validates that metadata matches the requested crate, and converts search failures into diagnostics.

## Important APIs/data structures

`CrateLocator` holds search configuration: crate name, exact `--extern` paths, expected SVH, extra filename, target tuple, file search paths, proc-macro mode, and metadata-only mode. `CratePaths` records a dependency root for diagnostics. `CrateFlavor` distinguishes rlib, rmeta, dylib, and sdylib interface. `CrateRejections` records why candidates were rejected. `CrateError` is the local error enum reported through `errors.rs`.

Key methods are `CrateLocator::new`, `for_proc_macro`, `for_target_proc_macro`, `maybe_load_library_crate`, `find_library_crate`, `find_commandline_library`, `extract_lib`, `extract_one`, `crate_matches`, and `into_error`.

## Control flow

Search starts with exact `--extern` paths when available; otherwise it scans target search paths by filename prefix/suffix, optionally first using dependency `extra_filename`. Candidates are grouped by filename hash into rlib/rmeta/dylib/interface sets. `extract_lib` reads metadata in priority order, validates at most one accepted crate hash, and builds a `Library` with available source paths.

`get_metadata_section` dispatches metadata extraction by flavor. Rlibs and dylibs use `MetadataLoader`; rmetas are memory-mapped; sdylib interfaces are compiled to temporary rmeta files with the current compiler and `-Zbuild-sdylib-interface`. Metadata blobs are checked for version compatibility before acceptance.

If no library is accepted, `into_error` packages collected rejection reasons for `CrateError::report`.

## Dependencies

The module depends on session file search, target specs, `MetadataLoader`, `Library`, `CrateSource`, owned slices, memory maps, tempfile, `MetadataBlob`, `METADATA_HEADER`, and diagnostics in `errors.rs`.

## Integration points

`creader` constructs `CrateLocator` instances during crate resolution and proc-macro loading. Linkage selection later consumes the `CrateSource` paths discovered here.

## Risks

Filename filtering is intentionally broad and relies on metadata validation to reject false positives. Exact path handling must avoid over-canonicalizing user-visible diagnostics while still deduplicating symlinked files. Stub metadata and sdylib interface handling are subtle: full metadata must be found when object libraries contain only stubs. Version mismatch and target triple rejection drive important user diagnostics.

## Test/build signals

Crate loading UI tests for `--extern`, missing crates, multiple candidates, target triple mismatch, incompatible rustc version, rmeta-only builds, proc macros, and sdylib interfaces are key. `cargo check -p rustc_metadata` catches type/API drift.
