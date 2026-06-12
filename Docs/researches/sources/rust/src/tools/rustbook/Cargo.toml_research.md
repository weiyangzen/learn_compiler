# Research: sources/rust/src/tools/rustbook/Cargo.toml

## Purpose

Defines the `rustbook` package and its small workspace, including a related `error_index_generator` member.

## Important APIs and Data Structures

The manifest declares package name/version/license/edition and dependencies on `clap`, `mdbook-driver` with search, `mdbook-i18n-helpers`, local `mdbook-spec`, local `mdbook-trpl`, and `tracing-subscriber` with env-filter support.

## Control Flow

Cargo uses this manifest to resolve the book-building binary and path preprocessors. The dependency features enable command-line parsing, mdBook build/test execution, search support, localization preprocessing, and logging configuration.

## Dependencies

Depends on Cargo 2021-edition semantics, local Rust documentation package paths, and registry crates pinned by `Cargo.lock`.

## Integration Points

Integrated with `src/main.rs`, which uses every listed dependency to construct the CLI and configure mdBook preprocessors.

## Risks

Risks include path dependency movement in the Rust source tree, mdBook API changes, and lockfile updates required after dependency edits.

## Test and Build Signals

Signals are `cargo check --manifest-path .../rustbook/Cargo.toml --locked` and running `rustbook build` or `rustbook test` against a sample book.
