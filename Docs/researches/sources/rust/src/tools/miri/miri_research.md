# Research: sources/rust/src/tools/miri/miri

## Purpose

This Bash wrapper builds `miri-script` with a stable toolchain and then executes the resulting helper binary. It provides the developer-facing `./miri` command used for building, testing, running, formatting, benchmarking, and toolchain setup.

## Important APIs/Data Structures

- `ROOT_DIR` is the directory containing the wrapper.
- `TARGET_DIR` defaults to `miri-script/target`, keeping the helper's own build artifacts separate.
- `TOOLCHAIN="+stable"` avoids accidentally using the `+miri` toolchain to build the maintenance script.
- `MIRI_IN_RA` switches to JSON diagnostics, default toolchain, root-dir diagnostics, and the repository `target` directory for rust-analyzer integration.

## Control Flow

The script sets strict error handling, computes paths, conditionally adjusts cargo flags for rust-analyzer, runs `cargo build --manifest-path miri-script/Cargo.toml`, prints a stable-toolchain hint on failure, then invokes `debug/miri-script` directly with all original arguments.

## Dependencies

It depends on Bash, Cargo or `$CARGO`, a stable Rust toolchain, and the `miri-script` crate. In rust-analyzer mode it uses unstable Cargo `-Zroot-dir`, so the active toolchain must support that mode.

## Integration Points

All `./miri <command>` workflows enter through this wrapper and dispatch into `miri-script/src/main.rs`. Avoiding `cargo run` prevents rustup environment changes from interfering with the helper's own toolchain management.

## Risks

If stable is not installed, the wrapper fails before any maintenance command can run. The target directory choice is intentional; changing it can mix helper artifacts with Miri's main target artifacts. Direct binary invocation assumes the debug build path produced by Cargo.

## Test/Build Signals

Useful signals are `./miri build`, `./miri check`, `./miri test`, and `MIRI_IN_RA=1 ./miri check`. The first visible failure mode is inability to build `miri-script`.
