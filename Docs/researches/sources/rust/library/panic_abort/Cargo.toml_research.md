# Research: sources/rust/library/panic_abort/Cargo.toml

## Purpose

`Cargo.toml` defines the `panic_abort` runtime crate, which implements Rust panics by aborting instead of unwinding.

## Important APIs and Data Structures

- Package metadata names the crate `panic_abort`, version `0.0.0`, edition `2024`, and describes abort-backed panic handling.
- `[lib]` disables crate-local tests, benches, and docs for this runtime crate.
- The base dependency is the workspace `core` shim package `rustc-std-workspace-core`.
- Android adds `libc` without default features.
- Android and zkVM add `alloc` for panic payload message extraction.

## Control Flow

Cargo uses this manifest to resolve the panic runtime crate and target-specific dependencies. The target cfg tables decide whether platform message support has the dependencies needed by `src/android.rs` or `src/zkvm.rs`.

## Dependencies

The manifest depends on local Rust library workspace crates and conditionally on crates.io `libc`. `alloc` is only pulled for targets whose abort-message shims need owned string payload support.

## Integration Points

This manifest integrates `panic_abort` into the Rust library workspace as one of the selectable panic runtimes. The compiler and standard library build system link it when `-C panic=abort` or target defaults require abort semantics.

## Risks

Incorrect target dependency cfgs can break platform-specific modules at compile time. Enabling tests/docs/benches could try to use unsupported runtime crate modes. Missing `alloc` on Android or zkVM would break downcasting of `String` panic payloads.

## Test and Build Signals

Useful signals are successful `panic_abort` compilation for generic, Android, and zkVM targets. Cargo metadata should show `libc` only for Android and `alloc` only for Android/zkVM.
