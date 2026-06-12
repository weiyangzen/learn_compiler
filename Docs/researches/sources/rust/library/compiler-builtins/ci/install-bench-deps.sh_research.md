# Research: sources/rust/library/compiler-builtins/ci/install-bench-deps.sh

## Purpose
This script installs system and Rust dependencies required for instruction-count benchmarking.

## Important APIs/Data Structures
It builds a Bash `deps` array containing `valgrind`, `gdb`, and `libc6-dbg`, adding `gcc-multilib` for i686 targets. It reads `BENCHMARK_RUSTC` and optionally a target argument.

## Control Flow
The script updates apt, installs dependencies, updates/defaults rustup to `BENCHMARK_RUSTC`, adds the benchmark target when provided, reads the `gungraun` crate version from Cargo metadata with `jq`, and installs matching `gungraun-runner` via `cargo binstall`.

## Dependencies
It depends on Bash, sudo apt, rustup, Cargo, `jq`, `cargo-binstall`, and workspace metadata with the `icount` feature.

## Integration Points
This prepares the environment for `bench-icount.sh`, ensuring the runner version matches the library crate dependency.

## Risks
Host package availability and sudo privileges are external assumptions. If Cargo metadata changes or `gungraun` is renamed/removed, runner installation fails. i686 cross-benchmarking requires multilib support.

## Test/Build Signals
Successful runs leave the requested Rust toolchain active and `gungraun-runner` installed. Any apt/rustup/cargo command failure stops the script because `set -eux` is active.
