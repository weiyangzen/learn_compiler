# Research: sources/rust/src/etc/rust_analyzer_helix.toml

## Purpose
This Helix editor configuration sets rust-analyzer up for a Rust compiler checkout. It isolates analyzer checks in `build-rust-analyzer` and documents the required `WORKSPACE_ROOT` replacement.

## Important APIs/data structures
The file uses TOML tables under `[language-server.rust-analyzer.config]`, nested sections for `check`, `rustfmt`, `procMacro`, `rustc`, `cargo`, and `cargo.buildScripts`, plus `[language-server.rust-analyzer.environment]` and a `[[language]]` entry for Rust-related file extensions.

## Control flow
Helix loads the rust-analyzer server configuration, passes linked projects and override commands during LSP startup, and maps `fixed`, `pp`, and `mir` files to Rust syntax. Check and build-script execution are routed through `python3 x.py check` with JSON output and the separate build directory.

## Dependencies
It depends on Helix, rust-analyzer, Python 3, `x.py`, Rust bootstrap build artifacts, rustfmt, the proc-macro server, and manual replacement of `WORKSPACE_ROOT` with the absolute checkout path.

## Integration points
The config connects Helix LSP behavior to the Rust compiler workspace and bootstrap-produced tools. Environment variables `RUSTC` and `CARGO` point rust-analyzer at stage0 compiler binaries.

## Risks
The comments note that Helix cannot derive the workspace root inside this config, so leaving `WORKSPACE_ROOT` unchanged breaks rustfmt and compiler binary paths. Some paths use `build/host` while check commands use `build-rust-analyzer`; users must have the expected artifacts in both locations or adjust paths.

## Test/build signals
Validation is opening a Rust file in Helix and confirming rust-analyzer starts, check diagnostics arrive from `x.py`, proc macros expand, and rustfmt runs with edition 2024. The `x fmt --check` command is the documented way to fetch required formatter/proc-macro artifacts.
