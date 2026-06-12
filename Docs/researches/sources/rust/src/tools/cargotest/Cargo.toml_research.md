# Research: sources/rust/src/tools/cargotest/Cargo.toml

## Purpose

This manifest defines the `cargotest` binary package used to exercise Cargo against selected external repositories. The package name is `cargotest2`, while the produced binary is explicitly named `cargotest`.

## Important APIs and Data Structures

The manifest contains package metadata and a `[[bin]]` entry mapping `cargotest` to `main.rs`. There are no external dependencies; the implementation relies on the Rust standard library and command-line tools.

## Control Flow

Cargo builds `main.rs` as the `cargotest` executable. Runtime behavior is entirely controlled by the binary source and command-line arguments supplied by the Rust test infrastructure.

## Dependencies

Build-time dependencies are limited to Cargo and the standard library. Runtime execution expects `git` and a Cargo binary path supplied as an argument.

## Integration Points

This crate integrates with Rust CI or bootstrap checks that want to validate Cargo behavior on pinned real-world repositories. The binary naming keeps compatibility with existing invocations.

## Risks

Because the manifest has no dependency declarations, any future source change needing a crate must update this file. The package name differs from the binary name, which can surprise direct `cargo run -p` users.

## Test and Build Signals

Signals include `cargo build --bin cargotest`, successful invocation with a Cargo path and output directory, and stable external-repository test runs from `main.rs`.
