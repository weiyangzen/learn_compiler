# Research: sources/rust/src/tools/clippy/tests/compile-test.rs

## Purpose
This Rust file is a test harness or integration test for Clippy tooling. It validates repository conventions, compiletest execution, lint output, or cargo-driver behavior within the listed subset. The file has 702 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn internal_extern_flags`, `fn new`, `fn base_config`, `fn run_ui`, `fn run_internal_tests`, `fn run_ui_toml`, `fn run_ui_cargo`, `fn main`, `fn ui_cargo_toml_metadata`, `fn markdown`, `fn spawn`, `fn applicability_ord`, and additional helpers. Notable attributes/features include `#![feature(rustc_private)]`, `#![warn(rust_2018_idioms, unused_lifetimes)]`, `#![allow(unused_extern_crates)]`, `#[expect(`, `#[expect(clippy::assertions_on_constants)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state; test functions or compiletest setup drive assertions rather than exposing a library API; command-line parsing builds a config structure before execution branches on flags or subcommands.

## Dependencies
The file imports `use askama::Template`, `use askama::filters::Safe`, `use cargo_metadata::Message`, `use cargo_metadata::diagnostic::{Applicability, Diagnostic}`, `use clippy_config::ClippyConfiguration`, `use clippy_lints::declared_lints::LINTS`, `use clippy_lints::deprecated_lints::{DEPRECATED, DEPRECATED_VERSION, RENAMED}`, `use declare_clippy_lint::LintInfo`, among others.

## Integration Points
Integrated by Clippy repository tests, compiletest orchestration, or convention checks run from cargo test/CI.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; unsafe code or unsafe lint fixtures must preserve exact diagnostics.

## Test/Build Signals
Signals come from `cargo test` for Clippy test crates, compiletest status, formatting checks, and CI convention checks.
