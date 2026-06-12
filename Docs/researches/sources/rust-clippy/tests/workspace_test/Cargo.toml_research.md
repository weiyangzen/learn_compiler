# Research: sources/rust-clippy/tests/workspace_test/Cargo.toml

## Purpose
Workspace manifest for the Clippy workspace fixture.

## Important APIs/Data Structures
`[package]` names the root `workspace_test` crate; `[workspace]` lists `subcrate`, `pass-no-mod-with-dep-in-subdir`, and `pass-mod-with-dep-in-subdir` members.

## Control Flow
Cargo reads this manifest as the command working directory for `tests/workspace.rs`; no Rust control flow exists.

## Dependencies
Depends on Cargo workspace semantics and relative member paths.

## Integration Points
Integrates all workspace-test crates used by Clippy integration tests.

## Risks
Changing member paths or edition can invalidate workspace tests.

## Test/Build Signals
Validated when `tests/workspace.rs` invokes `cargo clippy` in this directory.
