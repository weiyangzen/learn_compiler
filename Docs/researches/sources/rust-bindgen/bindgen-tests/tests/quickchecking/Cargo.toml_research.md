# Research: sources/rust-bindgen/bindgen-tests/tests/quickchecking/Cargo.toml

## Purpose
This Cargo manifest configures the `quickchecking` crate used by bindgen's quickchecking tests. It defines how the randomized header generator and predicate runner are compiled.

## Important APIs/Data Structures
Important manifest fields include package name `quickchecking`, edition `unspecified`, and dependencies `name`, `description`, `version`, `path`.

## Control Flow
Cargo reads this manifest, resolves dependencies, builds the library and binary targets, and then lets the quickchecking tests execute Rust code from `src/`.

## Dependencies
The dependency surface is declared directly in the manifest: `name`, `description`, `version`, `path`.

## Integration Points
`sources/rust-bindgen/bindgen-tests/tests/quickchecking/Cargo.toml` ties the quickchecking support crate into Cargo so bindgen's test suite can run fuzz-style C header generation.

## Risks
Version or feature changes in quickcheck, clap, tempfile, or bindgen can change generator behavior, CLI parsing, or predicate execution even when the local Rust code is unchanged.

## Test/Build Signals
A successful `cargo test` or targeted quickchecking run confirms that the manifest resolves and that the Rust support crate builds with the expected dependency graph.
