# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/imp/build.rs

## Purpose

Teaches Cargo/rustc about the custom `cfg(rust_analyzer)` condition for the proc-macro fixture crate.

## Important APIs and Data Structures

The only function is `main`, which prints `cargo:rustc-check-cfg=cfg(rust_analyzer)`.

## Control Flow

Cargo runs the script before compiling the fixture; rustc then accepts `cfg(rust_analyzer)` as a known conditional name for lint checking.

## Dependencies

Depends only on Cargo build-script output conventions.

## Integration Points

This build script is copied into the staging fixture by `proc-macro-test/build.rs` and applies to the nested `proc-macro-test-impl` build.

## Risks

The script does not set the cfg, only registers it for checking. Tests should not expect `cfg(rust_analyzer)` code to be enabled from this file alone.

## Test and Build Signals

Build signal is the emitted `cargo:rustc-check-cfg` line during fixture compilation.
