# Research: sources/rust/library/compiler-builtins/libm/build.rs

## Purpose

Runs crate build configuration for `libm`. It delegates environment parsing and cfg emission to shared `configure.rs` using the `Library::Libm` profile.

## Important APIs/Data Structures

The script declares `mod configure`, imports `Config` and `Library`, prints `cargo:rerun-if-changed` for itself and `configure.rs`, builds `Config::from_env(Library::Libm)`, and calls `configure::emit(&cfg)`.

## Control Flow

Cargo executes this script before compiling the crate. The script establishes rerun triggers, reads Cargo/target environment through `Config::from_env`, then emits `cargo:rustc-cfg` and `cargo:rustc-check-cfg` lines through `configure::emit`.

## Dependencies

The only code dependency is sibling `configure.rs`. Runtime inputs are Cargo build-script environment variables such as `TARGET`, `OUT_DIR`, `OPT_LEVEL`, feature variables, and target cfg variables.

## Integration Points

The emitted cfgs control `src/lib.rs`, architecture modules, intrinsic use, no-panic assertions, and float-type availability. This script is the bridge from Cargo features/target metadata to conditional Rust code.

## Risks

Any panic in environment parsing aborts the build. Missing rerun directives for new configuration inputs could make Cargo reuse stale cfg output, while incorrect `Library::Libm` selection would emit the wrong cfg set.

## Test/Build Signals

Signals are build-script stdout lines consumed by Cargo, optional `cargo:warning` messages when verbose mode is enabled through `configure.rs`, and compile-time cfg-dependent behavior.
