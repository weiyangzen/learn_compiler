# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/src/lib.rs

## Purpose
This is the public root of `base-db`. It re-exports core database/input types, defines salsa input wrappers for files and roots, declares the `SourceDatabase` trait, and provides shared queries for crate sets and source-root relationships.

## Important APIs/Data Structures
Important exports include `FileChange`, `EditionedFileId`, crate graph types, source-root types, target/version types, and VFS path types. Local definitions include `FxIndexSet`, `FxIndexMap`, `impl_intern_key!`, `unsafe_update_eq`, LRU constants, `Files`, `LibraryRoots`, `LocalRoots`, `FileText`, `FileSourceRootInput`, `SourceRootInput`, `SourceDatabase`, `Nonce`, `CrateWorkspaceData`, `AllCrates`, `InternedSourceRootId`, and `DbPanicContext`.

## Control Flow
`Files` stores and updates salsa input handles in `DashMap`s, creating inputs on first write and using setters on updates. `SourceDatabase` exposes file text, source roots, path resolution, crate maps, and revision identity. `set_all_crates_with_durability`, `all_crates`, `source_root_crates`, and `relevant_crates` provide global crate lookup. `DbPanicContext` installs a panic hook that prints salsa backtraces and extra frames.

## Dependencies
The file depends on `salsa`, `salsa-macros`, `query-group`, `dashmap`, `rustc-hash`, `semver`, `triomphe`, `vfs`, standard atomics/thread-local state, and local `change`, `editioned_file_id`, `input`, and `target` modules.

## Integration Points
Concrete databases in higher crates implement `SourceDatabase`. `FileChange` uses the setter methods defined here. HIR and IDE layers read crate sets, file text, source roots, and target/toolchain metadata through this public API.

## Risks
Missing file text or source-root mappings panic, so callers must install inputs in the right order. `unsafe_update_eq` relies on caller-provided pointer validity. Global all-crates queries warn against use in incrementality-sensitive HIR code. Panic-hook output writes to stderr only during panics.

## Test/Build Signals
`cargo check -p base-db` validates macro expansion and trait signatures. Runtime signals include successful project load, correct `relevant_crates` results, and useful panic context when a salsa query fails.
