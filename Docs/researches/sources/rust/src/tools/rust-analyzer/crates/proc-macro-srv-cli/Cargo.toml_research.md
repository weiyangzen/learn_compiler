# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/Cargo.toml

## Purpose

Defines the standalone `rust-analyzer-proc-macro-srv` package, binary, library surface, dependencies, dev test fixtures, and feature gates for sysroot ABI support.

## Important APIs and Data Structures

Important manifest sections are `[package]`, `[lib]`, `[dependencies]`, `[dev-dependencies]`, `[features]`, and `[[bin]]`. The binary is named `rust-analyzer-proc-macro-srv`; `sysroot-abi` forwards to both `proc-macro-srv` and `proc-macro-api`, while `in-rust-tree` enables rustc-private integration.

## Control Flow

Cargo uses this manifest to build a no-doctest library and the CLI binary from `src/main.rs`. Tests pull in `proc-macro-test` as a proc-macro fixture and depend on `expect-test`, `paths`, `span`, `tt`, and `intern`.

## Dependencies

Depends on workspace crates `proc-macro-srv` and `proc-macro-api`, plus `clap` with only the `std` feature. Feature dependencies determine whether the CLI can actually run the server loop.

## Integration Points

This manifest connects the API crate, server crate, and CLI entry point. It also wires the integration tests that exercise legacy JSON and bidirectional postcard main-loop behavior.

## Risks

Without `sysroot-abi`, the binary builds but returns an unsupported error when asked to run. Dependency versions and feature forwarding must remain synchronized with proc-macro-api/proc-macro-srv protocol and ABI requirements.

## Test and Build Signals

Build signals include `cargo check -p proc-macro-srv-cli`, `cargo test -p proc-macro-srv-cli --features sysroot-abi`, and CLI smoke checks for `--version` and `--format` parsing.
