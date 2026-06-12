# Research: sources/rust/src/tools/rust-analyzer/xtask/src/util.rs

## Purpose

Provides small filesystem utilities shared by rust-analyzer xtask commands, mainly recursive file discovery and directory removal.

## Important APIs and Data Structures

The visible APIs are `list_files`, `list_rust_files`, and `rm_rf`. `list_files` returns sorted `PathBuf` entries using `WalkDir`; `list_rust_files` filters by `.rs`; `rm_rf` removes a path if present.

## Control Flow

File listing walks a root recursively, unwraps each walk entry, filters to files, sorts paths for deterministic output, and returns them. Removal checks existence first, then delegates to `xshell::Shell::remove_path`.

## Dependencies

Depends on `walkdir`, `xshell`, `anyhow`, and standard `Path`/`PathBuf`. It has no project-specific knowledge beyond being used by xtask code.

## Integration Points

Used by tidy and other xtask modules that need deterministic traversal of project files. Sorting is important for stable diagnostics and reproducible command behavior.

## Risks

Risks include `unwrap` on walk errors and strict UTF/path assumptions in downstream users. `rm_rf` silently succeeds when the path is absent, which is convenient but can hide unexpected missing outputs.

## Test and Build Signals

Build signals are compile-time use by xtask modules and any tidy/codegen tests that traverse the tree. Behavior can be smoke-tested by listing known directories and removing temporary paths.
