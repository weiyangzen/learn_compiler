# Research: sources/rust/compiler/rustc_codegen_cranelift/Cargo.toml

## Purpose

`Cargo.toml` defines the cg_clif compiler backend crate as a Rust 2024 dylib and declares the Cranelift, object-file, debug-info, and utility crates needed to compile it.

## Important APIs/Data Structures

The manifest exposes package metadata, `crate-type = ["dylib"]`, synchronized Cranelift `0.131.0` dependencies, `target-lexicon`, `gimli`, `object`, `indexmap`, `smallvec`, and optional `cranelift-jit`/`libloading`. Feature flags are `unstable-features`, `jit`, `inline_asm_sym`, and `unwinding`; rust-analyzer metadata marks the crate as `rustc_private`.

## Control Flow

Cargo resolves the manifest through `Cargo.lock`, then `build_backend.rs` invokes `CargoProject::build` with release mode, selected feature flags, and rustc-private allowances. Optional features are toggled by build-system command-line flags.

## Dependencies

The manifest depends on rustc-private compiler crates provided by the selected nightly toolchain, external crates from the lockfile, and feature settings passed by the build system.

## Integration Points

It is the root project for `build_system/build_backend.rs`, the source of the backend dylib consumed by `rustc-clif`, `rustdoc-clif`, `cargo-clif`, sysroot builds, tests, ABI Cafe, and benchmarks.

## Risks

Cranelift crates must stay in sync, the nightly rustc API must match the source, and optional features can change performance or supported behavior. Local or git patch overrides are commented but can easily make builds non-reproducible if enabled without updating the lockfile.

## Test/Build Signals

Primary build signals are successful `cargo build --locked --release` and `./y.sh build`. Test signals are successful example compilation, sysroot construction, `./y.sh test`, `./y.sh abi-cafe`, and `./y.sh bench` when their prerequisites are available.
