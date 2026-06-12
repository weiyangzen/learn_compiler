# Research: sources/rust/src/tools/rust-analyzer/crates/toolchain/Cargo.toml

## Purpose
This manifest defines the `toolchain` crate, whose role is discovering `cargo`, `rustc`, `rustup`, and related executables for rust-analyzer. It is a small workspace crate with doctests disabled.

## Important APIs/Data Structures
The manifest exposes a library crate named `toolchain`. It depends on `home` for locating a user's home directory and workspace `camino` for UTF-8 path types used by the crate API.

## Control Flow
Cargo uses this file to build the library with the workspace edition, authors, license, repository, rust-version, and lint settings. There are no binaries, examples, or feature gates defined here.

## Dependencies
Direct dependencies are `home = "0.5.11"` and `camino.workspace = true`. The crate inherits workspace lint policy and common package metadata.

## Integration Points
The crate is consumed by rust-analyzer components that need a normalized way to locate toolchain executables and build `std::process::Command` values. Disabling doctests keeps crate-level documentation examples from becoming an extra build obligation.

## Risks
The dependency surface is intentionally tiny; changes to `camino` path semantics or the `home` crate's behavior can affect executable discovery. Adding features or binaries here would change workspace build shape.

## Test/Build Signals
The key signal is that `cargo check -p toolchain` compiles under workspace lints. Since doctests are disabled, normal unit/integration tests in dependent crates provide most behavioral coverage.
