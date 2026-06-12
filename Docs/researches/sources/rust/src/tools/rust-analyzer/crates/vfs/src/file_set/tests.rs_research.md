# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/file_set/tests.rs

## Purpose
This file contains unit tests for `FileSetConfig` partitioning behavior over virtual paths. The tests focus on prefix matching correctness.

## Important APIs/Data Structures
The tests use `FileSetConfig::builder`, `add_file_set`, `build`, `Vfs::default`, `Vfs::set_file_contents`, `VfsPath::new_virtual_path`, and `FileSet::len`.

## Control Flow
Each test builds a file-set configuration, populates an in-memory VFS with virtual files, partitions the VFS, converts each set to its length, and asserts the expected distribution. `path_prefix` verifies longest matching roots. `name_prefix` verifies sibling roots with similar names are separate. `name_prefix_partially_matches` verifies `/foo/bar_baz.rs` is not classified under `/foo/bar`.

## Dependencies
The file imports all items from the parent `file_set` module with `use super::*`, so it depends on the same crate-local VFS and path types.

## Integration Points
These tests validate a core invariant used by rust-analyzer source-root partitioning. Correct partitioning affects module lookup, dependency/source-root isolation, and salsa invalidation boundaries.

## Risks
The tests use only virtual paths, so real-path encoding and platform-specific path behavior are covered elsewhere or not at all. They do not test duplicate roots, default-only configs, deleted files, or `resolve_path`.

## Test/Build Signals
Running `cargo test -p vfs file_set` should execute these tests. Passing assertions provide direct signal that prefix classification uses directory-aware longest-prefix matching.
