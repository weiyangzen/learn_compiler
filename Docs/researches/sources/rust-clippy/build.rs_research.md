# Research: sources/rust-clippy/build.rs

## Purpose
This build script forwards build profile information and sets up Clippy version metadata.

## Important APIs/data structures
It prints `cargo:rustc-env=PROFILE=...`, emits `cargo:rerun-if-changed=build.rs`, and invokes `rustc_tools_util::setup_version_info!()`.

## Control flow
Cargo runs the script before compiling the top-level Clippy crate. The script reads `PROFILE`, emits build directives to stdout, and expands the version-info macro.

## Dependencies
It depends on Cargo build-script protocol, `std::env::var("PROFILE")`, and the `rustc_tools_util` build dependency.

## Integration points
The compiled Clippy binaries receive profile and version metadata used by runtime reporting.

## Risks
`PROFILE` is unwrapped because Cargo should always set it; unusual invocation contexts could panic. Version metadata depends on `rustc_tools_util` behavior.

## Test/build signals
Any top-level Cargo build exercises this script. Failure would appear before crate compilation.
