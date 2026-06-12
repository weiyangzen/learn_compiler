# Research: sources/rust/src/build_helper/Cargo.toml

## Purpose

This manifest defines the `build_helper` Rust crate used by bootstrap and CI tooling for shared helper code.

## Important APIs and Data Structures

The package metadata declares name `build_helper`, version `0.1.0`, edition `2021`, and license `MIT OR Apache-2.0`. Dependencies include `serde`, `serde_derive`, and `serde_json`, matching the metrics and serialization modules exported by the crate.

## Control Flow

Cargo reads this manifest to resolve the crate as a library package. Feature-gated code in `src/lib.rs` can enable optional modules while the dependency set supplies serialization support for metrics structures.

## Dependencies

It depends on Cargo workspace resolution and crates.io/workspace versions for serde crates. The source modules under `src/build_helper/src` are the implementation side of this manifest.

## Integration Points

Bootstrap, citool, and tests import `build_helper` as a shared crate. Its manifest determines edition compatibility and what helper modules can use without adding dependencies elsewhere.

## Risks

Changing dependencies or edition can affect bootstrap tool compilation. Adding heavy dependencies here increases build cost for tools that only need small helpers. Removing serde support breaks metrics JSON parsing and citool integration.

## Test and Build Signals

Signals are `cargo check -p build_helper`, workspace lockfile consistency, and downstream crates such as `citool` compiling against the exported helper modules.
