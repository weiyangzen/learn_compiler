# Research: sources/rust/src/tools/clippy/declare_clippy_lint/Cargo.toml

## Purpose
This manifest configures a Clippy support crate in the listed subset, declaring package metadata and dependency edges needed by its Rust sources. The file has 10 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Important data is declarative TOML: tables `[package]`, `[package.metadata.rust-analyzer]`; keys `name`, `version`, `edition`, `repository`, `license`, `rustc_private`. These values are the API surface consumed by cargo, Clippy configuration loading, lintcheck, rustfmt, or rustup.

## Control Flow
There is no runtime control flow in this file. Control passes to the consuming tool, which parses these keys and changes build, lint, fixture, or configuration behavior accordingly.

## Dependencies
The manifest tables include `[package]`, `[package.metadata.rust-analyzer]`; dependency declarations and package metadata are consumed by cargo or the Clippy cargo test harness.

## Integration Points
Integrated by `clippy_lints` lint declarations and by `clippy-driver` registration through `LintListBuilder`.

## Risks
metadata values are often intentionally minimal or invalid; normalizing them can remove the test condition.

## Test/Build Signals
Signals come from `cargo metadata`, crate compilation, feature resolution, and any tests that depend on this manifest.
