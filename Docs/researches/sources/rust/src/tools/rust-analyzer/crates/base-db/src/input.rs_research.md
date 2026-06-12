# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/src/input.rs

## Purpose
This module specifies rust-analyzer's core input model: source roots, crate graph construction, crate metadata, cfg/env data, proc-macro loading state, and crate dependency traversal. It is the main boundary between project loading and derived analysis.

## Important APIs/Data Structures
Major types include `SourceRootId`, `SourceRoot`, `CrateGraphBuilder`, `CrateBuilderId`, `CrateBuilder`, `CrateName`, `CrateDisplayName`, `CrateOrigin`, `LangCrateOrigin`, `ReleaseChannel`, `CrateData`, `ExtraCrateData`, `Env`, `Dependency`, `Crate`, `CratesMap`, `UniqueCrateData`, `ProcMacroLoadingError`, `ProcMacroPaths`, and `CyclicDependenciesError`.

## Control Flow
Project loading builds a `CrateGraphBuilder` with `add_crate_root`, then adds edges with `add_dep`, which rejects cycles by searching for an existing reverse path. `set_in_db` recursively converts builder IDs into salsa `Crate` inputs, reusing existing inputs from `CratesMap` when data is unchanged, disambiguating duplicate root files, and updating the topologically ordered all-crates set. Utility flows extend graphs, remove filtered crates, compute transitive dependencies, and manage environment entries.

## Dependencies
The module depends on `cfg::CfgOptions`, `HashableCfgOptions`, `intern::Symbol`, `la_arena`, `rustc_hash`, `dashmap`, `salsa`, `span::Edition`, `triomphe::Arc`, `vfs`, and exports from `crate::SourceDatabase`.

## Integration Points
`change.rs` installs crate graphs through `set_in_db`. `lib.rs` re-exports most public types and defines all-crates queries. Higher-level project model code lowers Cargo/sysroot metadata into these structures. HIR crates consume `Crate`, dependencies, cfg options, editions, origins, and root file IDs.

## Risks
The module is incrementality-sensitive: unnecessary changes to crate identity can invalidate large dependency subgraphs. Duplicate root files require a disambiguator containing crate data and cfg options. Some traversal helpers explicitly warn against use in `hir-*` crates because they reduce incrementality. Proc-macro loading errors distinguish hard from soft failures and affect diagnostics.

## Test/Build Signals
Inline tests cover indirect and direct cyclic dependency detection, basic graph construction, and crate-name dash normalization. `cargo test -p base-db` exercises these paths, while full analyzer tests validate project loading and crate graph updates.
