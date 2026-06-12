# Research: sources/rust/src/tools/miri/cargo-miri/src/setup.rs

## Purpose

`setup.rs` builds or locates the custom sysroot required by cargo-miri, then returns the sysroot path for later Miri invocations.

## Important APIs and Data Structures

Important APIs are `setup`, `rustc_build_sysroot::{SysrootBuilder, SysrootConfig, BuildMode, SysrootStatus}`, `VersionMeta`, and helper functions such as `miri_for_host`, `get_sysroot_dir`, `cargo`, `ask_to_run`, and `show_error`. Key environment inputs include `MIRI_SYSROOT`, `MIRI_LIB_SRC`, `MIRI_NO_STD`, `RUSTC_STAGE`, and `MIRI_CALLED_FROM_SETUP`.

## Control Flow

`setup` decides whether this is only setup, whether to print the sysroot, and whether an existing `MIRI_SYSROOT` should be honored. It locates Rust library sources from `MIRI_LIB_SRC` or rustup `rust-src`, optionally asks to install `rust-src`, validates the source path, chooses no-std vs with-std configuration, constructs a Cargo command that routes rustc through cargo-miri, sets sysroot build flags, invokes `SysrootBuilder::build_from_source`, reports cache/build status, and optionally prints the sysroot path.

## Dependencies

It depends on `rustc-build-sysroot`, `rustc_version`, Cargo, rustup when installing sources, and local utility wrappers.

## Integration Points

The file integrates cargo-miri with Rust source trees, sysroot caching, bootstrap builds, custom targets, and the later `MIRI_SYSROOT` consumed by phase code.

## Risks

Risks include missing or wrong `library` source paths, no-std target heuristics that need overrides, bootstrap-specific `RUSTC_REAL` behavior, and accidental reuse of a user-provided stale sysroot. The setup path overwrites sysroot build rustflags by design.

## Test and Build Signals

Signals are `cargo miri setup`, `cargo miri setup --print-sysroot`, CI sysroot builds for many targets, and successful follow-on `cargo miri run/test` using the returned sysroot.
