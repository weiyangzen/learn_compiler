# Research: sources/rust/library/core/Cargo.toml

## Purpose
This manifest describes the Rust `core` library crate for Cargo-facing metadata, feature declarations, and lint configuration.

## Important APIs/Data Structures
The `[package]` section sets `name = "core"`, version `0.0.0`, license, repository, description, disables autotests/autobenches, and uses edition 2024. `[lib]` disables test and bench harnesses. `[features]` defines `panic_immediate_abort`, `optimize_for_size`, `debug_refcell`, and `llvm_enzyme`. `[lints.rust.unexpected_cfgs]` configures allowed cfg names and feature cfg values.

## Control Flow
There is no runtime control flow. Cargo and rustc consume this metadata to configure crate compilation and cfg checking.

## Dependencies
The manifest declares no crate dependencies. It depends on Cargo/rustc support for edition 2024, feature cfgs, and `unexpected_cfgs` lint configuration.

## Integration Points
The manifest is part of the standard library workspace build. Comments note edition coupling with tools and tests elsewhere. The unexpected cfg allowlist supports internal imports from portable SIMD and stdarch plus target reliability cfgs.

## Risks
Changing edition or feature names can affect many compiler and library build paths. Tightening unexpected cfgs without updating internal cfg producers can create warnings or failures.

## Test/Build Signals
Signals are Cargo/rustc manifest parsing and successful `core` builds under the configured feature/cfg matrix.
