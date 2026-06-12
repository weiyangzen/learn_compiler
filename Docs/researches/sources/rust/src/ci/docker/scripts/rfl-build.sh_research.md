# Research: sources/rust/src/ci/docker/scripts/rfl-build.sh

## Purpose
This script tests Rust compiler integration with Rust for Linux by building selected Linux Rust targets, docs, expanded source, Clippy, and formatting targets.

## Important APIs/Data Structures
`LINUX_VERSION=v7.1-rc1` pins the Rust-for-Linux tree. `BUILD_DIR` points to `build/x86_64-unknown-linux-gnu`, and `BUILD_TARGETS` lists selected Rust kernel object/doctest targets.

## Control Flow
It builds rustc, rustdoc, cargo, clippy, and rustfmt, fetches the Linux repository at the pinned version, installs the Linux-required bindgen version, writes a CI kernel config fragment, configures Linux, builds selected Rust objects and doctests, generates Rust docs, builds macro-expanded source, reruns selected targets under Clippy, and runs rustfmt.

## Dependencies
It depends on Rust bootstrap `x.py`, git, Cargo, Linux kernel build tooling, LLVM mode, bindgen, and network access to the Rust-for-Linux repository.

## Integration Points
`jobs.yml` defines `x86_64-rust-for-linux` with this workflow. It exercises Rust compiler, rustdoc, rustfmt, Clippy, bindgen, and Linux Kbuild integration together.

## Risks
The pinned Linux version, bindgen minimum version, and kernel config options can drift relative to compiler behavior. It does not link the full kernel, so it may miss C-side or final link regressions.

## Test/Build Signals
Signals include successful selected object builds, generated docs, successful `.rsi` macro expansion, Clippy pass, and rustfmt target completion.
