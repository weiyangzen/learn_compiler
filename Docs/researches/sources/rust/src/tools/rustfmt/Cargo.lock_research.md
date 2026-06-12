# Research: sources/rust/src/tools/rustfmt/Cargo.lock

## Purpose
This generated Cargo lockfile pins the dependency graph for the `rustfmt-nightly` package so `cargo build --locked`, `cargo test`, and install tasks resolve reproducibly. It is especially important because rustfmt is distributed inside the Rust toolchain and the CI scripts explicitly require locked dependency resolution.

## Important APIs/Data Structures
The file uses Cargo lockfile version 4 and consists of `[[package]]` tables with `name`, `version`, registry `source`, `checksum`, and dependency lists. Key local packages are `rustfmt-nightly` and `rustfmt-config_proc_macro`; most other entries are registry dependencies such as `clap`, `cargo_metadata`, `serde`, `toml`, `tracing`, `ignore`, `regex`, and platform-specific `windows-*` crates.

## Control Flow
Cargo consumes the file during resolution rather than at runtime. The graph anchors dependency versions declared in `Cargo.toml`, expands transitive dependencies, and selects platform-specific alternatives as needed for the host target.

## Dependencies
The lockfile mirrors the main manifest and includes CLI, metadata, config, diagnostics, Unicode, TOML, tracing, and test support dependencies. Rust compiler private crates are not represented because the manifest notes they are loaded from the sysroot.

## Integration Points
It is read by `cargo build --locked`, `cargo install --locked`, and the CI shell scripts. It also indirectly coordinates with the nested `config_proc_macro` crate because that path dependency is represented in the root graph.

## Risks
Manual edits can desynchronize checksums or dependency versions from Cargo's resolver output. Drift from nested lockfiles may produce surprising behavior when subcrates are built independently.

## Test/Build Signals
The strongest signals are `cargo build --locked`, `cargo test`, and `cargo install --path . --force --locked`; CI also builds the root package with all features on nightly.
