# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/src/change.rs

## Purpose
This file defines `FileChange`, the transactional unit used to apply source-root, file-text, and crate-graph changes to a `SourceDatabase`.

## Important APIs/Data Structures
`FileChange` contains `roots: Option<Vec<SourceRoot>>`, `files_changed: Vec<(FileId, Option<String>)>`, and `crate_graph: Option<CrateGraphBuilder>`. Public methods are `set_roots`, `change_file`, `set_crate_graph`, and `apply`. Helper functions choose salsa durability for roots and file text.

## Control Flow
Callers accumulate changes in a `FileChange`. `apply` first installs roots, assigns each file to a `SourceRootId`, and updates `LocalRoots` and `LibraryRoots`. It then updates changed file text with durability based on the file's source root. Finally, if a crate graph was supplied, it stores it in the database and returns the resulting `CratesIdMap`.

## Dependencies
The file depends on `SourceDatabase`, `SourceRoot`, source-root singleton inputs, `CrateGraphBuilder`, `CratesIdMap`, salsa setters and durability, `vfs::FileId`, `FxHashSet`, `triomphe::Arc`, and tracing spans.

## Integration Points
This is the bridge from external project/VFS loading into salsa inputs. It is called after IO has already been lowered elsewhere, and it updates the inputs consumed by parsing, source-root resolution, and crate graph queries.

## Risks
File removal is represented as empty text because the code cannot actually delete a file input. Durability choices are critical: library roots get more durable file text than local roots. Applying file changes before source-root mappings exist would panic through database access.

## Test/Build Signals
There are no direct tests in this file. Signals come from `base-db` crate tests, integration tests that reload projects, and successful incremental analysis after VFS or Cargo metadata changes.
