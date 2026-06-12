# Research: sources/rustc_codegen_gcc/tests/cross_lang_lto/Cargo.toml

## Purpose

This Cargo manifest defines the `cross_lang_lto` test crate. It is the Rust half of a C/Rust linker-plugin LTO smoke test and declares no dependencies.

## Important APIs and Data Structures

The important data is the `[package]` table with edition `2024`, plus dependency/profile tables declared by the file.

## Control Flow

Cargo reads the manifest, resolves local dependencies, and builds the crate as part of the backend smoke or integration scenario. The file itself is declarative.

## Dependencies

It depends on Cargo manifest semantics, the adjacent lockfile when present, and any local path dependencies named in `[dependencies]`.

## Integration Points

It integrates with the corresponding test directory and with `y cargo` or direct Cargo invocations used to exercise the GCC backend.

## Risks

Risks are stale lockfiles, package names drifting from test scripts, and profile settings no longer matching the behavior the test is meant to cover.

## Test and Build Signals

Signals are `cargo metadata --locked`, `cargo check --locked`, and successful backend builds for the crate.
