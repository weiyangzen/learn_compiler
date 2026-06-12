# Research: sources/rust/src/tools/replace-version-placeholder/Cargo.toml

## Purpose
This manifest defines the `replace-version-placeholder` utility package.

## Important APIs/Data Structures
The package metadata sets Rust 2021 edition and version `0.1.0`. Dependencies are local `tidy` and `walkdir = "2"`.

## Control Flow
Cargo builds a small source-rewriting binary from `src/main.rs`. The manifest has no features or custom targets.

## Dependencies
It relies on Rust's in-tree `tidy` helper crate for walking/filtering and `walkdir` through that workflow.

## Integration Points
The tool is intended to be run against a Rust checkout root and participates in release/version maintenance by replacing `CURRENT_RUSTC_VERSION` markers.

## Risks
The manifest does not constrain rewrite behavior; all path selection and filtering are in the binary source.

## Test/Build Signals
Build success verifies access to the local `tidy` crate. There are no manifest-declared tests.
