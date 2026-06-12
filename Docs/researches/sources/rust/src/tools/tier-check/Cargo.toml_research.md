# Research: sources/rust/src/tools/tier-check/Cargo.toml

## Purpose

`Cargo.toml` declares the `tier-check` tool crate, a small Rust workspace tool package.

## Important APIs and Data Structures

The manifest defines `[package]` metadata: `name = "tier-check"`, `version = "0.1.0"`, `edition = "2024"`, and dual `MIT OR Apache-2.0` license. The `[dependencies]` table is empty.

## Control Flow

There is no executable control flow in the manifest. Cargo reads it to identify the package, edition, license metadata, and dependency graph. With no dependencies, resolution contains only the local crate and standard tooling inputs.

## Dependencies

The crate has no declared third-party dependencies. It depends on Cargo's manifest parser and the Rust 2024 edition toolchain.

## Integration Points

The manifest is the build entry for `src/tools/tier-check`. It integrates with the larger Rust workspace/tooling layout through Cargo package discovery and any repository scripts that invoke the tool.

## Risks

Adding dependencies or changing edition/license metadata affects workspace resolution and policy checks. An empty dependency table means implementation code must rely on `std` unless this manifest is updated.

## Test and Build Signals

Useful signals are `cargo check --manifest-path sources/rust/src/tools/tier-check/Cargo.toml` and workspace tool builds. Manifest syntax errors or unsupported edition settings fail during Cargo metadata/check.
