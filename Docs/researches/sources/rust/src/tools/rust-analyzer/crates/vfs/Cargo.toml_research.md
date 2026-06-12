# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/Cargo.toml

## Purpose
This manifest defines the `vfs` crate, rust-analyzer's virtual file system abstraction and loader interface.

## Important APIs/Data Structures
The crate is a library with doctests disabled. Dependencies indicate its main data structures: hashed path interning, ordered change maps, finite-state prefix maps for file-set classification, channels for loader communication, and path abstractions.

## Control Flow
Cargo builds the crate under workspace metadata and lints. The manifest has no feature flags, binaries, or examples.

## Dependencies
Direct dependencies are workspace `rustc-hash`, `tracing`, `indexmap`, `crossbeam-channel`, `paths`, and `stdx`, plus `fst = "0.4.7"` and `nohash-hasher`.

## Integration Points
`vfs` is used by rust-analyzer's database layer and filesystem loader implementations such as `vfs-notify`. `paths` provides absolute and relative path types; `crossbeam-channel` supports the `loader` module's message sender.

## Risks
Changes to `fst`, hashing, or ordered map behavior can affect file-set partitioning, file ID stability, or change ordering. Because doctests are disabled, examples in docs are not automatically verified here.

## Test/Build Signals
`cargo check -p vfs` is the basic build signal. Unit tests in `file_set/tests.rs` and `vfs_path/tests.rs` cover key path classification and virtual path edge cases.
