# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/Cargo.toml

## Purpose
This manifest defines the `project-model` crate, which represents real-world Rust project layouts for rust-analyzer and lowers Cargo or custom JSON project data toward crate graph construction.

## Important APIs and Data Structures
The crate is a library with doctests disabled. Its public Rust APIs are defined in `src/lib.rs`, while this manifest selects dependencies for Cargo metadata, serialization, target/cfg parsing, workspace paths, arenas, and toolchain command execution. The feature set contains default-empty features and `in-rust-tree`.

## Control Flow
Build behavior is mostly standard workspace library compilation. The optional `in-rust-tree` feature enables rustc-private integration in source via `cfg_attr` and `extern crate rustc_driver`.

## Dependencies
Workspace dependencies include `anyhow`, `cargo_metadata`, `rustc-hash`, `semver`, `serde`, `serde_json`, `serde_derive`, `temp-dir`, `toml`, `tracing`, `triomphe`, `la-arena`, `itertools`, and local crates `base-db`, `intern`, `span`, `cfg`, `paths`, `stdx`, and `toolchain`. `expect-test` is a dev-dependency used by `src/tests.rs`.

## Integration Points
The dependency set supports the listed project-model files: Cargo metadata ingestion, `.cargo/config` parsing, lockfile-copy handling, sysroot probing, toolchain cfg/target/version queries, and snapshot-style crate graph tests.

## Risks
The crate depends heavily on external command output and `cargo_metadata` schema compatibility. The `in-rust-tree` feature requires nightly/rustc-private availability. Workspace dependency versions and local crate contracts must stay aligned with rust-analyzer internals.

## Test and Build Signals
`expect-test` signals snapshot tests under `src/tests.rs`. Successful builds validate that local crate APIs and serialized metadata assumptions remain compatible. Feature builds should include default and `in-rust-tree` where that environment is available.
