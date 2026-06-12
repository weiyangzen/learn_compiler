# Research: sources/rust/src/tools/miri/cargo-miri/src/util.rs

## Purpose

`util.rs` contains shared process, metadata, serialization, path, and cleanup helpers for cargo-miri.

## Important APIs and Data Structures

Important APIs are `show_error!`, `CrateRunEnv`, `CrateRunInfo`, `MiriCommand`, `escape_for_toml`, `find_miri`, `miri`, `miri_for_host`, `cargo`, `flagsplit`, `exec`, `exec_with_pipe`, `ask_to_run`, `get_cargo_metadata`, `local_crates`, `debug_cmd`, `get_target_dir`, `get_sysroot_dir`, `clean_sysroot`, and `clean_target_dir`.

## Control Flow

`CrateRunEnv::collect` captures rustc args, environment, current directory, and optionally stdin. `CrateRunInfo::store` serializes run metadata as JSON. Command helpers create Miri/Cargo commands with the right environment. `exec` replaces the current process on Unix or waits and exits elsewhere; `exec_with_pipe` spawns with piped stdin. Metadata helpers forward selected Cargo flags, derive local crate names, and compute cache/target directories. Cleanup helpers remove sysroot and target directories idempotently.

## Dependencies

It depends on `cargo_metadata`, `directories`, `serde`, `serde_json`, standard process/fs/io/path APIs, and the local `arg` module.

## Integration Points

This module is used by every cargo-miri phase: storing runnable crate artifacts, invoking Miri/Cargo/rustdoc, querying workspace metadata, preserving environment, and cleaning caches.

## Risks

Capturing the full environment can preserve surprising build-time values. `flagsplit` is intentionally simple and space-based, so it does not implement shell quoting. `exec` behavior differs by Unix vs non-Unix, and cleanup refuses to delete a custom `MIRI_SYSROOT`.

## Test and Build Signals

Signals are cargo-miri integration tests, JSON artifact compatibility, `cargo miri clean`, and verbose command output with `-v`.
