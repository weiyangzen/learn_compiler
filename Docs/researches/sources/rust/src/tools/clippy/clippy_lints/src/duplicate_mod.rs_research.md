# Research: sources/rust/src/tools/clippy/clippy_lints/src/duplicate_mod.rs

## Purpose
This module implements `DUPLICATE_MOD`, a suspicious lint that detects the same source file being loaded as a Rust module more than once.

## Important APIs/Data Structures
`DuplicateMod` stores a deterministic `BTreeMap<PathBuf, Modules>`, keyed by canonicalized module file path. `Modules` stores the original local path, all module item spans, and lint-level specs for each load.

## Control Flow
`check_item` records non-inline loaded modules whose source file resolves to a local canonical path. `check_crate_post` scans recorded paths with at least two loads, fulfills `expect` levels, filters allowed/expected spans, and emits a multi-span diagnostic labeling the first and duplicate loads.

## Dependencies
It depends on rustc AST module loading metadata, source-map filenames, canonical filesystem paths, lint-level specs, `MultiSpan`, and Clippy diagnostics.

## Integration Points
As an early pass, it observes module declarations before late semantic analysis. It integrates with rustc lint levels so `allow` and `expect` on individual module declarations are respected.

## Risks
Canonicalization can fail for virtual or inaccessible files, causing the lint to skip them. Symlinks and path attributes are normalized by canonical path, which is intended but filesystem-dependent.

## Test/Build Signals
Tests should cover duplicate `mod` declarations, `#[path]` aliases, inline modules ignored, allow/expect lint levels, symlink or relative path normalization where feasible, and deterministic output ordering.
