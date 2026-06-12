# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/vfs_path/tests.rs

## Purpose
This file tests virtual-path basename and extension extraction. It documents edge cases for roots, directories, trailing slashes, dotfiles, and ordinary extensions.

## Important APIs/Data Structures
The test uses private `VirtualPath` directly from the parent module and calls `name_and_extension`.

## Control Flow
The single `virtual_path_extensions` test constructs virtual paths and asserts returned `(name, extension)` pairs. It expects `/` to return `None`, directories with or without trailing slash to return the directory name without extension, dotfiles without another dot to have no extension, and `.file.rs` or `file.rs` to return `Some("rs")`.

## Dependencies
The test imports the parent module with `use super::*` and otherwise has no external dependencies.

## Integration Points
The tested behavior supports `VfsPath::name_and_extension`, which can be used by file filtering and path-aware analysis logic on virtual paths.

## Risks
Coverage is narrow: it does not exercise virtual joins, prefix stripping, multiple trailing slashes, empty strings, relative fragments, or real paths. Because `VirtualPath` is private, regressions may appear indirectly through `VfsPath` APIs.

## Test/Build Signals
Running `cargo test -p vfs virtual_path_extensions` provides direct signal for this edge-case matrix. Cross-platform real-path behavior needs separate tests.
