# Research: sources/rust/compiler/rustc_public_bridge/Cargo.toml

## Purpose

This manifest defines the `rustc_public_bridge` crate, the rustc-side proxy crate used by `rustc_public` to access compiler queries and internal data.

## Important APIs and Data Structures

- Package name: `rustc_public_bridge`.
- Version: `0.0.0`.
- Edition: `2024`.
- Dependencies are path dependencies on rustc internal crates: `rustc_abi`, `rustc_data_structures`, `rustc_hir`, `rustc_hir_pretty`, `rustc_middle`, `rustc_session`, `rustc_span`, and `rustc_target`.

## Control Flow

Cargo loads this manifest to compile the bridge crate with access to rustc internal crates. There is no runtime control flow in the manifest itself.

## Dependencies

All dependencies are local rustc workspace crates and are tidy-alphabetized in the dependency block.

## Integration Points

The source files in `rustc_public_bridge/src` rely on this manifest to expose internal compiler context, bridge tables, allocation helpers, and MIR body construction to `rustc_public`.

## Risks

The crate is tightly coupled to rustc internals through path dependencies. Any dependency rename, crate split, or edition/lint requirement change can break the bridge build.

## Test and Build Signals

The primary signal is `cargo` or rustbuild successfully compiling `rustc_public_bridge` with these internal dependencies. Manifest checks should preserve tidy alphabetical ordering.
