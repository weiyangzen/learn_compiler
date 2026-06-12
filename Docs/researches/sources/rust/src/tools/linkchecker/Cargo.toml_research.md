# Research: sources/rust/src/tools/linkchecker/Cargo.toml

## Purpose

Declares the `linkchecker` binary package for validating local links in generated Rust documentation HTML.

## Important APIs/Data Structures

The manifest sets edition 2024, binary path `main.rs`, and dependencies on `regex`, `html5ever`, and `urlencoding`.

## Control Flow

Cargo builds the root `main.rs` binary and its integration tests under `tests/`.

## Dependencies

Depends on HTML tokenization and URL fragment encoding crates.

## Integration Points

Used by Rust documentation builds and by `linkcheck.sh` for book CI workflows.

## Risks

Edition 2024 and dependency API changes can affect build compatibility. Runtime link target behavior is in source, not manifest.

## Test/Build Signals

Build signals include successful binary and test compilation; integration tests use `CARGO_BIN_EXE_linkchecker`.
