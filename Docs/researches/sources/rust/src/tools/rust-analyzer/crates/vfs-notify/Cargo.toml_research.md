# Research: sources/rust/src/tools/rust-analyzer/crates/vfs-notify/Cargo.toml

## Purpose
This manifest defines `vfs-notify`, the concrete file loading and watching implementation for rust-analyzer's VFS loader trait.

## Important APIs/Data Structures
The crate is a library with doctests disabled. Its dependency set combines filesystem walking, OS notification, parallel loading, channels, path abstractions, and rust-analyzer's `vfs` crate.

## Control Flow
Cargo builds the library using workspace metadata and lints. There are no features declared in this manifest; behavior is controlled in source by loader configuration rather than Cargo features.

## Dependencies
Direct dependencies are workspace `tracing`, `crossbeam-channel`, `stdx`, `vfs`, `paths`, and `rustc-hash`, plus `walkdir = "2.5.0"`, `notify = "8.2.0"`, and `rayon = "1.10.0"`.

## Integration Points
The crate plugs into the `vfs::loader::Handle` abstraction and sends loader messages back to rust-analyzer. `notify` handles live filesystem events, while `walkdir` and `rayon` handle initial scans.

## Risks
The manifest pins external filesystem-watching behavior to `notify` and recursive walking to `walkdir`; both can have platform-specific behavior. Dependency upgrades may change event kinds, symlink handling, or watcher semantics.

## Test/Build Signals
`cargo check -p vfs-notify` verifies dependency compatibility. Runtime confidence requires integration tests or manual runs on supported platforms because file watching behavior is platform-dependent and explicitly noted as likely fragile in source comments.
