# Research: sources/rust-clippy/clippy_dummy/build.rs

## Purpose
This build script prevents the dummy Clippy crate from building and prints a helpful migration message.

## Important APIs/data structures
The script uses `term::{stderr, Attr, color}` to emit colored output. `main` calls `foo`, falls back to plain `eprintln!` if terminal coloring is unsupported, and exits with status 1. `foo` writes the formatted error/help message.

## Control flow
`main` attempts terminal output, prints a plain fallback on error, then unconditionally terminates the build with failure. `foo` sequences bold and color attributes, writes the error line, help prefix, rustup command, and resets terminal attributes.

## Dependencies
It depends on Cargo build-script execution and the `term` crate.

## Integration points
Triggered by `clippy_dummy/Cargo.toml` via `build = 'build.rs'`.

## Risks
The script is deliberately non-recoverable. Terminal coloring can fail, but the fallback keeps the user-facing message intact.

## Test/build signals
The expected signal is a failed build with either colored or plain guidance to run `rustup component add clippy`.
