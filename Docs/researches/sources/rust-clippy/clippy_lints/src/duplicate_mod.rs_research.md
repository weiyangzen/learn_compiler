# Research: sources/rust-clippy/clippy_lints/src/duplicate_mod.rs

## Purpose
Implements `DUPLICATE_MOD`, detecting the same source file loaded as a Rust module more than once.

## Important APIs/Data Structures
`DuplicateMod` stores a deterministic `BTreeMap<PathBuf, Modules>`, where `Modules` keeps the local path, all module item spans, and per-span lint levels. It uses loaded non-inline module metadata from AST `ModKind::Loaded`.

## Control Flow
During `check_item`, the pass records each non-inline loaded module whose source filename resolves to a local canonical path. During `check_crate_post`, it filters paths with fewer than two uses, respects `allow` and `expect` levels, fulfills expectations, and emits a `MultiSpan` labeling the first load and duplicate loads.

## Dependencies
Depends on early AST items, source-map filenames, filesystem canonicalization, rustc lint level APIs, and `MultiSpan`.

## Integration Points
This is a crate-level aggregation lint: diagnostics are delayed until all module declarations are seen.

## Risks
Canonicalization can fail for virtual or missing files, suppressing the lint. Path-based comparison may be sensitive to symlinks and source-map filename kinds.

## Test/Build Signals
Tests should cover duplicate `mod` with `#[path]`, nonduplicate modules, allow/expect levels, deterministic ordering, symlink/canonical path behavior if supported, and diagnostic labels.
