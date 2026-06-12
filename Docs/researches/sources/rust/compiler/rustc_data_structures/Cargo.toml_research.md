# Research: sources/rust/compiler/rustc_data_structures/Cargo.toml

## Purpose

`Cargo.toml` defines the `rustc_data_structures` compiler crate package metadata and dependency set.

## Important APIs/Data Structures

- Package name is `rustc_data_structures`, version `0.0.0`, edition `2024`.
- General dependencies include collection, hashing, arena, index, serialization, graphviz, thread-pool, tracing, and utility crates.
- Target-specific dependencies add Windows APIs, `libc` on Unix, `memmap2` off wasm32, and `portable-atomic` where 64-bit atomics are unavailable.
- Tidy comments mark alphabetically sorted dependency regions.

## Control Flow

Cargo/rustbuild reads the package metadata, resolves common dependencies, then conditionally resolves platform-specific dependency blocks according to the compilation target. Feature flags are specified for `smallvec`, `hashbrown`, `rustc-stable-hash`, and Windows API groups.

## Dependencies

This manifest depends on sibling compiler crates via relative paths and on crates.io packages. It relies on rustbuild's workspace configuration to provide compiler-specific crate versions and target selection.

## Integration Points

Every source file in `rustc_data_structures` builds under this manifest. The manifest also determines which OS-specific file-locking implementation can compile through cfg-selected dependencies.

## Risks

Dependency version bumps can affect compiler determinism and bootstrap reproducibility. Removing target-specific dependencies can break platform modules that are not built on the host doing the edit.

## Test/Build Signals

Signals are `cargo check`/rustbuild for `rustc_data_structures` across Unix, Windows, wasm, and targets without 64-bit atomics, plus tidy checks for sorted dependency sections.
