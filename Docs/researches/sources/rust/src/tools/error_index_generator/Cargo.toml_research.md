# Research: sources/rust/src/tools/error_index_generator/Cargo.toml

## Purpose

Declares the `error_index_generator` tool package used to generate Rust compiler error-code documentation.

## Important APIs/Data Structures

The manifest sets edition 2021, places the package in the `../rustbook` workspace, depends on `mdbook-driver` with search support and `mdbook-summary`, and defines the binary path as `main.rs`.

## Control Flow

Cargo builds `main.rs` as the `error_index_generator` binary with mdBook-related dependencies available.

## Dependencies

Depends on the rustbook workspace and mdBook crates; the Rust source also uses rustc private crates through `#![feature(rustc_private)]`, which are not declared as Cargo dependencies.

## Integration Points

Integrated into Rust documentation/bootstrap generation rather than as a standalone crates.io package.

## Risks

Workspace path or mdBook dependency version drift can break builds. Rustc private crate linkage requires the correct compiler build environment.

## Test/Build Signals

Build signals are cargo metadata resolution for the rustbook workspace and successful compilation of the binary under bootstrap.
