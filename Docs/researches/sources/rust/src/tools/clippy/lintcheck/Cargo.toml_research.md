# Research: sources/rust/src/tools/clippy/lintcheck/Cargo.toml

## Purpose
This manifest configures a Clippy support crate in the listed subset, declaring package metadata and dependency edges needed by its Rust sources. The file has 27 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Important data is declarative TOML: tables `[package]`, `[dependencies]`; keys `name`, `version`, `description`, `readme`, `license`, `repository`, `categories`, `edition`, `publish`, `default-run`, `cargo_metadata`, `clap`, `crossbeam-channel`, `diff`. These values are the API surface consumed by cargo, Clippy configuration loading, lintcheck, rustfmt, or rustup.

## Control Flow
There is no runtime control flow in this file. Control passes to the consuming tool, which parses these keys and changes build, lint, fixture, or configuration behavior accordingly.

## Dependencies
The manifest tables include `[package]`, `[dependencies]`; dependency declarations and package metadata are consumed by cargo or the Clippy cargo test harness.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
metadata values are often intentionally minimal or invalid; normalizing them can remove the test condition; package policy fields interact with Clippy cargo lints and MSRV handling.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
