# Research: sources/rust-clippy/clippy_config/src/lib.rs

## Purpose
This is the crate root for `clippy_config`, exposing configuration parsing, metadata, and shared config types.

## Important APIs/data structures
It enables `rustc_private`, sets lint levels, imports rustc private crates, declares modules `conf`, `metadata`, and public `types`, and re-exports `Conf`, `get_configuration_metadata`, `lookup_conf_file`, `sanitize_explanation`, and `ClippyConfiguration`.

## Control flow
There is little runtime control flow here. Compilation wires modules and exports the public API consumed by other Clippy crates.

## Dependencies
It depends on rustc private crates such as `rustc_errors`, `rustc_hir`, `rustc_middle`, `rustc_session`, and `rustc_span`, plus the local modules.

## Integration points
The top-level Clippy package and lint crates import this crate to read user configuration and associated type definitions.

## Risks
Use of `rustc_private` binds the crate to the Rust compiler source/toolchain layout. Re-export changes are API changes for sibling Clippy crates.

## Test/build signals
Signals are successful compilation of `clippy_config` and downstream crates that import its re-exports.
