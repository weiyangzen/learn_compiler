# Research: sources/rustfmt/config_proc_macro/Cargo.lock

## Purpose
Pins dependency versions for the `rustfmt-config_proc_macro` procedural macro crate.

## Important APIs/data structures
The lockfile records packages `proc-macro2`, `quote`, `syn`, `unicode-ident`, `serde`, `serde_derive`, and the local macro crate.

## Control flow
No source control flow exists. Cargo uses this file during `--locked` builds and tests to reproduce dependency resolution.

## Dependencies
Locks the proc-macro parsing/quoting stack and dev-only serde derive support used by generated trait implementations.

## Integration points
Consumed when building or testing `sources/rustfmt/config_proc_macro`, including the CI helper's `run_tests_in_dir`.

## Risks
Pinned versions can lag parser behavior expected by newer Rust syntax. The lockfile format is version 3, so Cargo compatibility differs from the CI helper lockfile.

## Test/build signals
`cargo build --locked` and `cargo test` in `config_proc_macro` validate that locked dependencies resolve and compile.
