# Research: sources/rust/src/tools/clippy/tests/lint_message_convention.rs

## Purpose
This Rust file is a test harness or integration test for Clippy tooling. It validates repository conventions, compiletest execution, lint output, or cargo-driver behavior within the listed subset. The file has 117 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn new`, `fn lint_message_convention`, `struct Message`. Notable attributes/features include `#![warn(rust_2018_idioms, unused_lifetimes)]`.

## Control Flow
test functions or compiletest setup drive assertions rather than exposing a library API.

## Dependencies
The file imports `use std::ffi::OsStr`, `use std::path::PathBuf`, `use std::sync::LazyLock`, `use regex::RegexSet`.

## Integration Points
Integrated by Clippy repository tests, compiletest orchestration, or convention checks run from cargo test/CI.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from `cargo test` for Clippy test crates, compiletest status, formatting checks, and CI convention checks.
