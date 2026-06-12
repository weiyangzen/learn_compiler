# Research: sources/rust/src/tools/bump-stage0/Cargo.toml

## Purpose

This manifest defines the `bump-stage0` bootstrap update tool. It pins the crate as a Rust 2021 binary that rewrites `src/stage0` from downloaded channel manifests.

## Important APIs and Data Structures

Cargo metadata declares package name, version, edition, and dependencies. Key dependencies are `build_helper` for stage0 parsing, `curl` for HTTP, `sha2` and `hex` for manifest hashes, `indexmap` for ordered manifest data, `serde` for deserialization, `toml` for manifest parsing, and `anyhow` for error context.

## Control Flow

Cargo uses this manifest when `x.py run src/tools/bump-stage0` builds the tool. The dependency graph supplies the runtime pieces used by `src/main.rs` to fetch manifests, deserialize them, collect checksums, and write the generated section of `src/stage0`.

## Dependencies

The crate depends on in-tree `../../build_helper` plus crates.io packages. `indexmap` enables `serde` support so downloaded manifest tables preserve useful ordering.

## Integration Points

The tool is part of the Rust bootstrap workflow and is invoked through the repository build system rather than as an independently published crate. Dependency compatibility must align with the in-tree Cargo lock and bootstrap constraints.

## Risks

Changing `toml`, `curl`, or `build_helper` behavior can alter stage0 output or network failure modes. The manifest is small, but dependency upgrades can affect reproducibility of bootstrap metadata parsing.

## Test and Build Signals

Signals are successful `cargo check` or `x.py run src/tools/bump-stage0`, successful dependency resolution in the Rust workspace, and unchanged stage0 output when run against the same manifests.
