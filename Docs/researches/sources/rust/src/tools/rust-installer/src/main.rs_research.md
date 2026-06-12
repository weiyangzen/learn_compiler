# Research: sources/rust/src/tools/rust-installer/src/main.rs

## Purpose

Provides the `rust-installer` command-line binary and dispatches subcommands to the library actors.

## Important APIs and Data Structures

Uses Clap derive on `CommandLine` and `Subcommand`. Variants are `Generate(installer::Generator)`, `Combine(installer::Combiner)`, `Script(installer::Scripter)`, and `Tarball(installer::Tarballer)`.

## Control Flow

`main` parses arguments, matches the subcommand, runs the corresponding actor, and adds contextual error messages such as `failed to generate installer` or `failed to combine installers`.

## Dependencies

Depends on `clap::Parser`, `anyhow::Context`, and actor types re-exported by the `installer` library crate.

## Integration Points

This is the target invoked by all four shell wrappers and direct Cargo runs. It is the boundary between shell-level packaging workflows and Rust implementation modules.

## Risks

Risks include subcommand name changes breaking wrappers and tests, and context strings being the only high-level clue when deeper operations fail.

## Test and Build Signals

Signals are `cargo run --manifest-path ... -- --help`, wrapper smoke tests, and the full `test.sh` suite.
