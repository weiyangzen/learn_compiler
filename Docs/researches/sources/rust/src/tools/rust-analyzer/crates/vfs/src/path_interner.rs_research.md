# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/path_interner.rs

## Purpose
This file maps `VfsPath` values to compact `FileId`s and back. It is the internal identity layer for VFS files.

## Important APIs/Data Structures
`PathInterner` wraps an `IndexSet<VfsPath, BuildHasherDefault<FxHasher>>`. Methods are `get`, `intern`, and `lookup`. `intern` returns the existing index or inserts a new path, then asserts the id is below `FileId::MAX`.

## Control Flow
Lookup by path uses `IndexSet::get_index_of`. Interning uses `insert_full`, which preserves stable insertion-order indices. Reverse lookup indexes into the set by raw `FileId`.

## Dependencies
The file depends on `indexmap::IndexSet`, `rustc_hash::FxHasher`, standard `BuildHasherDefault`, and crate-local `FileId` and `VfsPath`.

## Integration Points
`Vfs` uses this interner when allocating file ids, resolving `file_id(path)`, and mapping ids back to paths. Stable insertion-order ids are used throughout rust-analyzer as `FileId` handles.

## Risks
The interner never removes paths, so ids remain stable but memory grows with every path ever seen. `lookup` panics for invalid ids. `intern` asserts against a maximum id, which is a hard limit on total paths ever interned in a VFS instance.

## Test/Build Signals
Behavior is indirectly covered by VFS tests. Useful direct tests would verify id stability after duplicate interning, reverse lookup, missing-path lookup, and maximum-id behavior under controlled conditions.
