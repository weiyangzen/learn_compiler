# Research: sources/rust/src/tools/miri/miri-script/Cargo.toml

## Purpose

This manifest defines the `miri-script` crate, the Rust maintenance CLI behind the `./miri` wrapper. It deliberately declares its own workspace root so it can build on stable even when parent manifests use unstable Cargo features.

## Important APIs/Data Structures

- Package metadata: `name = "miri-script"`, edition 2024, Rust version 1.85, default binary `miri-script`.
- `[workspace]` is intentionally empty to stop Cargo from walking to a parent workspace.
- Dependencies provide filesystem traversal (`walkdir`), command execution (`xshell`), CLI derivation (`clap`), serialization (`serde*`), temporary directories, path macros, shell splitting, rustc version parsing, and error handling.

## Control Flow

Cargo uses this manifest to compile the helper binary. Runtime command dispatch lives in `src/main.rs` and `src/commands.rs`; this file only configures compilation and dependency resolution.

## Dependencies

Direct dependencies are all normal crates.io crates. The helper is built by the Bash wrapper using `+stable`, separate from the Miri/rustc-private toolchain used for the actual interpreter.

## Integration Points

The `sources/rust/src/tools/miri/miri` wrapper invokes Cargo with this manifest. `miri-script` then drives Cargo, rustup, rustfmt, hyperfine, LLVM coverage tools, and Miri's own crates.

## Risks

Raising `rust-version` or dependency versions can break the wrapper for contributors with older stable toolchains. Removing the local `[workspace]` section can make `miri-script` inherit parent workspace constraints and fail to build on stable.

## Test/Build Signals

Build with `cargo +stable build --manifest-path sources/rust/src/tools/miri/miri-script/Cargo.toml`. End-to-end signals are `./miri --help`, `./miri build`, and `./miri clippy`.
