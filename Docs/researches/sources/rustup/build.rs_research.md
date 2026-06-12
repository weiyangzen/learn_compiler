# Research: sources/rustup/build.rs

## Purpose

This build script validates the target tuple for rustup builds, exports `TARGET` for compiled code, and applies Windows MSVC linker hardening/options for `rustup-init`.

## Important APIs and Data Structures

Important APIs are `std::env::var`, `platforms::Platform::ALL`, Cargo build-script directives such as `cargo::rerun-if-env-changed`, `cargo::rustc-env`, and `cargo::rustc-link-arg-bin`. The main helper is `from_build()`.

## Control Flow

`main` declares watched env vars, calls `from_build()` to prefer `RUSTUP_OVERRIDE_BUILD_TUPLE`, warn for deprecated `RUSTUP_OVERRIDE_BUILD_TRIPLE`, or fall back to `TARGET`, aborts on unknown tuples, exports the actual `TARGET`, then conditionally emits MSVC linker flags for DLL search behavior, delay loading, warning-as-error, and stack size.

## Dependencies

It depends on Cargo build-script semantics, the `platforms` crate's target list, and Windows MSVC linker behavior.

## Integration Points

The script integrates with every Cargo build of rustup, cross-compilation CI matrices, and Windows installer security behavior in `rustup-init`.

## Risks

Risks include `platforms` lag for new targets, deprecated override usage, aborting bootstrap attempts, and Windows linker flags becoming incompatible with supported toolchains.

## Test and Build Signals

Signals are build-script stderr messages, Cargo reruns when target env vars change, successful cross-target CI builds, and Windows link success for `rustup-init`.
