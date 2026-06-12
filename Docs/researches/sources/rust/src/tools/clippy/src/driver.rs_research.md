# Research: sources/rust/src/tools/clippy/src/driver.rs

## Purpose
This file provides clippy-driver wrapper around rustc_driver and Clippy lint registration. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 338 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn arg_value`, `fn has_arg`, `fn test_arg_value`, `fn test_has_arg`, `fn track_clippy_args`, `fn track_files`, `fn config`, `fn display_help`, `fn main`, `fn help_message`, `struct DefaultCallbacks`, `struct RustcCallbacks`, and additional helpers. Notable attributes/features include `#![feature(rustc_private)]`, `#![warn(rust_2018_idioms, unused_lifetimes)]`, `#![warn(rustc::internal)]`, `#[cfg(feature = "jemalloc")]`, `#[expect(rustc::bad_opt_access, reason = "necessary in clippy driver to set `mir_opt_level`")]`, `#[cfg(feature = "internal")]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state; test functions or compiletest setup drive assertions rather than exposing a library API.

## Dependencies
The file imports `extern crate rustc_driver`, `extern crate rustc_interface`, `extern crate rustc_session`, `extern crate rustc_span`, `extern crate tikv_jemalloc_sys as _`, `use clippy_utils::sym`, `use declare_clippy_lint::LintListBuilder`, `use rustc_interface::interface`, among others.

## Integration Points
Integrated as the `clippy-driver` executable invoked directly by rustc-compatible flows and indirectly through `cargo clippy`.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from successful compilation of the owning crate and downstream tests that exercise this module.
