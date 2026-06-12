# Research: sources/rust/src/tools/clippy/clippy_dev/Cargo.toml

## Purpose

This manifest defines `clippy_dev`, the developer tooling crate behind `cargo dev`. It provides commands for formatting, lint metadata generation, lint scaffolding, setup, sync, release, and local lint execution.

## Important APIs and Data Structures

The manifest declares package metadata and dependencies on `chrono`, `clap`, `indoc`, `itertools`, `opener`, `rustc-literal-escaper`, and `walkdir`. Rust-analyzer metadata marks the crate as rustc-private.

## Control Flow

Cargo builds this crate when developers or CI run `cargo dev ...` from the Clippy repository. The `clap` dependency powers command-line parsing, while other dependencies support generation, docs serving, and code scanning.

## Dependencies

It depends on rustc-private crates referenced in source, external helper crates, and the surrounding Clippy repository layout. It is not a published crate.

## Integration Points

CI workflows build and execute this tool for `update_lints`, `fmt`, and `new_lint` checks. Maintainers use it for lint lifecycle management and environment setup.

## Risks

Tooling changes can affect many generated files. Dependencies such as `clap` influence CLI compatibility, and rustc-private coupling requires the in-tree toolchain.

## Test and Build Signals

Signals include `cargo build` in `clippy_dev`, `cargo test` in `clippy_dev`, successful `cargo dev update_lints --check`, `cargo dev fmt --check`, and `cargo dev new_lint` CI scenarios.
