# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/lib.rs

## Purpose
This is the main VFS implementation. It interns paths into `FileId`s, stores only file state and pending changes, and exposes change batches for rust-analyzer's incremental database.

## Important APIs/Data Structures
`FileId` is a compact `u32` handle with `from_raw` and `index`. `Vfs` owns a `PathInterner`, a `Vec<FileState>`, and an ordered `IndexMap<FileId, ChangedFile>`. `FileState` is `Exists(hash)`, `Deleted`, or `Excluded`. `ChangedFile` wraps a `FileId` and `Change`, with helpers for existence and change kind. `Change` stores create/modify contents plus hashes or delete. `ChangeKind` and `FileExcluded` are public enums.

## Control Flow
`set_file_contents` interns or allocates a file id, compares the new contents against the current state, hashes contents with `FxHasher`, records create/modify/delete changes, and updates file state. Multiple changes to the same file in one cycle are merged: delete wins over existing changes, create plus modify stays create with latest contents, delete followed by create collapses to modify, and identical hashes are ignored. `take_changes` drains the ordered change map. `iter` yields existing files only. `insert_excluded_file` allocates a path and marks it excluded without contents.

## Dependencies
The file depends on internal modules `anchored_path`, `file_set`, `loader`, `path_interner`, and `vfs_path`; external `indexmap`, `rustc_hash`, `nohash_hasher`, `paths`, `stdx::hash_once`, and `tracing`.

## Integration Points
Loader implementations send file contents to `Vfs::set_file_contents`. Analysis layers consume `take_changes` and file-set partitions to update salsa inputs. `FileId` is the common handle used across rust-analyzer to refer to files.

## Risks
Content equality is hash-based; hash collisions would suppress a real modification, though the hash choice is expected to be sufficient for this use. `FileId::MAX` limits interned file count. Excluded files are visible by id but ignore content updates, which callers must understand. Change merging logic is subtle and must preserve downstream create/modify/delete semantics.

## Test/Build Signals
Good signals include unit tests for change merging, excluded files, deleted-file iteration, file-id stability, and `take_changes` draining. Integration signals come from rust-analyzer reload and salsa invalidation tests.
