# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/fetch_crates.rs

## Purpose
This module collects non-local crate dependencies for the IDE dependency tree view.

## Important APIs/Data Structures
- `CrateInfo` contains optional crate name, optional version, and root `FileId`.
- `fetch_crates(db)` returns an `FxIndexSet<CrateInfo>` of all non-local crates.
- `crate_info` and `crate_name` normalize crate metadata from built and extra crate data.

## Control Flow
The function iterates `all_crates(db)`, reads each crate's data and extra data, filters out `CrateOrigin::Local`, converts remaining crates into `CrateInfo`, and collects them into an ordered set.

## Dependencies
It depends on `ide_db::base_db::{all_crates, CrateOrigin}` plus `FileId`, `FxIndexSet`, and `RootDatabase`.

## Integration Points
The result feeds the "Rust Dependencies" IDE panel described in the file comments. It intentionally excludes the current workspace/local crates so the view focuses on dependencies.

## Risks
Crate names are optional and derived from display names using canonicalization, so unnamed or unusual crates may appear without a name. Filtering by origin means changes in crate-origin classification directly change the dependency tree.

## Test/Build Signals
There are no local tests in this file. Build coverage comes from `cargo check -p ide`; behavioral coverage should come from IDE dependency tree integration tests or callers that verify local crates are excluded.
