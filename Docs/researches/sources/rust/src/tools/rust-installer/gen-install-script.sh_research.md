# Research: sources/rust/src/tools/rust-installer/gen-install-script.sh

## Purpose

Shell wrapper for generating an `install.sh` script from the embedded installer template without building a full installer image.

## Important APIs and Data Structures

Defines `abs_path`, computes `src_dir`, and runs `cargo run --manifest-path="$src_dir/Cargo.toml" -- script "$@"`.

## Control Flow

The wrapper resolves its directory with `CDPATH` disabled, then forwards arguments to the Rust CLI's `script` subcommand. Unlike generation/combination wrappers, it does not set `RUSTC_BOOTSTRAP`.

## Dependencies

Depends on Bash, Cargo in `PATH`, and the `Scripter` implementation in `src/scripter.rs`, which embeds `install-template.sh`.

## Integration Points

Integrates with consumers that need only a generated installer script, not an archive. It shares command-line fields with the Rust `Scripter` actor.

## Risks

Risks include failing when `cargo` is unavailable and divergence if the Rust subcommand name changes. Because all arguments are forwarded, validation is owned by the Rust CLI.

## Test and Build Signals

Signals are `sh gen-install-script.sh --help` and generating a script to a temporary path, then inspecting that template placeholders were replaced.
