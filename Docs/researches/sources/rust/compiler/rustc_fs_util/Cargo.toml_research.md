# Research: sources/rust/compiler/rustc_fs_util/Cargo.toml

## Purpose
This manifest defines the internal `rustc_fs_util` crate, a small filesystem utility crate used by rustc components that need path normalization, link-or-copy behavior, C-string conversion, and temp-directory helpers.

## Important APIs and Data Structures
The manifest sets `name = "rustc_fs_util"`, version `0.0.0`, edition `2024`, and one dependency: `tempfile = "3.7.1"`.

## Control Flow
There is no runtime control flow in this file. Cargo uses it to compile `src/lib.rs` with access to the `tempfile` crate.

## Dependencies
`tempfile` backs the `TempDirBuilder` wrapper in `src/lib.rs`. All other functionality uses the Rust standard library and platform cfgs.

## Integration Points
Rustc crates can depend on this crate for common filesystem behaviors without repeating platform-specific code. The manifest is the dependency boundary that keeps the crate lightweight.

## Risks
Adding dependencies here can affect compiler bootstrap layering. Updating `tempfile` can alter tempdir behavior, especially on Windows where the crate adds retry handling around `tempdir_in`.

## Test/Build Signals
The primary signal is successful `cargo check` or bootstrap build of `rustc_fs_util` and its users. Platform CI, especially Windows, is important for behavior that the manifest enables through `tempfile`.
