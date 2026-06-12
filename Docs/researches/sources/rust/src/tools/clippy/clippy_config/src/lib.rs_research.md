# Research: sources/rust/src/tools/clippy/clippy_config/src/lib.rs

## Purpose

`lib.rs` is the public entry point for the `clippy_config` crate. It enables rustc-private usage, declares modules, and re-exports the configuration API used by Clippy.

## Important APIs and Data Structures

The public exports are `Conf`, `get_configuration_metadata`, `lookup_conf_file`, `sanitize_explanation`, `ClippyConfiguration`, and the `types` module. It declares private `conf` and `metadata` modules plus external rustc crates.

## Control Flow

Compilation starts here, applies crate-level feature/warn/allow attributes, links rustc-private crates, and exposes the selected APIs for downstream Clippy crates.

## Dependencies

It depends on rustc private crates including `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_middle`, `rustc_session`, and `rustc_span`, plus local modules.

## Integration Points

Top-level Clippy and lint crates import this crate to read configuration and custom value types. Rust-analyzer metadata in Cargo.toml corresponds to the `#![feature(rustc_private)]` usage here.

## Risks

Changing re-exports is a public API change for in-tree Clippy crates. The crate cannot be compiled without the expected rustc-private environment.

## Test and Build Signals

Signals include dependent Clippy crates compiling, `cargo test` in `clippy_config`, and no unresolved rustc-private crate errors.
