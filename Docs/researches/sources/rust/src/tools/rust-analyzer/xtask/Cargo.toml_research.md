# Research: sources/rust/src/tools/rust-analyzer/xtask/Cargo.toml

## Purpose
This manifest defines the `xtask` helper binary used for rust-analyzer-specific build, install, release, metrics, and code generation tasks.

## Important APIs/Data Structures
The package is unpublished, edition 2024, and uses workspace MSRV. Dependencies include `anyhow`, `xshell`, `xflags`, `write-json`, `flate2`, `zip`, `time`, `stdx`, `proc-macro2`, `quote`, `ungrammar`, `either`, `itertools`, and `edition`.

## Control Flow
Cargo builds the binary from `src/main.rs`, which dispatches subcommands defined in `src/flags.rs`. The manifest intentionally comments "Avoid adding more dependencies to this crate."

## Dependencies
Dependencies support shell command execution, flag parsing, code generation, archive creation, JSON writing, and grammar parsing.

## Integration Points
The binary integrates with `.cargo/config` as `cargo xtask` and drives many repository maintenance workflows.

## Risks
Dependency additions increase bootstrap cost for a tool used in CI and developer maintenance paths. Version changes can affect generated output or archive behavior.

## Test/Build Signals
Run `cargo test -p xtask` for codegen tests and `cargo xtask <subcommand>` for task-specific validation.
