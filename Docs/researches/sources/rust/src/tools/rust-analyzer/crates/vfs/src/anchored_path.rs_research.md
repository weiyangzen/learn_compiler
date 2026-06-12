# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/anchored_path.rs

## Purpose
This file defines anchored relative paths for analysis-level path resolution. The type captures both a textual relative path and the file that gives that path filesystem or virtual-path context.

## Important APIs/Data Structures
`AnchoredPathBuf` owns an `anchor: FileId` and `path: String`. `AnchoredPath<'a>` borrows the path as `&'a str` with the same `anchor: FileId`. Both derive clone, equality, and debug traits.

## Control Flow
There are no methods in this file. Consumers construct anchored paths and pass them to resolver APIs, mainly `FileSet::resolve_path`, which resolves the path relative to the anchor file's containing directory.

## Dependencies
The only direct dependency is crate-local `FileId`.

## Integration Points
`AnchoredPath` integrates source-level attributes such as `#[path = "..."]` with VFS path universes. It allows resolution to distinguish identical relative strings that originate from different file systems, virtual roots, or source files.

## Risks
Because this type does not validate `path`, validation and normalization are delegated to the resolver. Callers must ensure the anchor `FileId` is present in the relevant `FileSet`; otherwise resolution will fail or panic depending on indexing paths.

## Test/Build Signals
Direct unit tests are absent. Coverage comes from `FileSet::resolve_path` tests and higher-level module resolution tests that use anchored paths for `mod` declarations and path attributes.
