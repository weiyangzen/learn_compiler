# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/file_set.rs

## Purpose
This file partitions VFS files into disjoint file sets and resolves anchored relative paths within those sets. It supports rust-analyzer source roots, including a default set for files not matching configured roots.

## Important APIs/Data Structures
`FileSet` stores two maps: `files: FxHashMap<VfsPath, FileId>` for path-to-id lookup and `paths: IndexMap<FileId, VfsPath>` for id-to-path lookup and iteration. `FileSetConfig` stores `n_file_sets` and an `fst::Map<Vec<u8>>` mapping encoded root prefixes to set indices. `FileSetConfigBuilder` accumulates root lists before building the FST. `PrefixOf` implements `fst::Automaton` to find prefixes of an encoded path.

## Control Flow
`FileSetConfigBuilder::build` encodes all root paths, sorts and deduplicates them, and builds an FST map. `partition` creates one `FileSet` per configured set plus one default set, iterates existing VFS files, classifies each file by its containing directory, and inserts it into the matching set. `classify` encodes the parent path, searches for matching prefixes, and keeps the longest matching prefix. `FileSet::resolve_path` looks up the anchor file, pops to its containing directory, joins the relative path, and looks up the resolved path.

## Dependencies
The file depends on `fst`, `indexmap`, `rustc_hash`, and crate-local `AnchoredPath`, `FileId`, `Vfs`, and `VfsPath`.

## Integration Points
File sets are pushed into rust-analyzer's analysis database to drive module resolution and source-root-sensitive invalidation. Loader entries define what is scanned and watched, while `FileSetConfig` defines how the resulting VFS files are partitioned for analysis.

## Risks
Path encoding is OS-dependent for real paths, so persisted FST data must not be treated as cross-platform. Prefix matching must classify by parent directory, not full file path, to avoid matching `/foo/bar_baz.rs` under `/foo/bar`. Duplicate roots are deduplicated by path only, so later duplicates do not create separate classifications.

## Test/Build Signals
`file_set/tests.rs` checks longest-prefix partitioning, sibling names like `/foo` and `/foo-things`, and partial prefix avoidance for `/foo/bar_baz.rs`. Higher-level module-resolution tests should cover `resolve_path`.
