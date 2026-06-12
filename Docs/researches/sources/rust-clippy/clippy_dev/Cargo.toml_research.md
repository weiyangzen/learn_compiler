# Research: sources/rust-clippy/clippy_dev/Cargo.toml

## Purpose
This manifest defines the `clippy_dev` developer tooling crate.

## Important APIs/data structures
The package is named `clippy_dev`, version `0.0.1`, edition 2024, with dependencies on `chrono`, `clap` derive, `indoc`, `itertools`, `opener`, `rustc-literal-escaper`, and `walkdir`. It is marked rustc-private for rust-analyzer.

## Control flow
Cargo reads this manifest to build and run the `cargo dev` tooling exercised by CI.

## Dependencies
It depends on command-line parsing, filesystem walking, date/time support, and rustc-private compatibility with the active toolchain.

## Integration points
The `clippy_dev.yml` workflow builds this crate and runs commands such as `cargo dev update_lints`, `cargo dev fmt`, and `cargo dev new_lint`.

## Risks
Dependency or toolchain changes can break developer automation even if Clippy runtime code is unaffected. Since this crate scaffolds source files, command behavior must stay aligned with repository layout.

## Test/build signals
Signals are successful `cargo build` in `clippy_dev`, `cargo test` where run, and CI checks for update-lints, formatting, and new-lint scaffolding.
