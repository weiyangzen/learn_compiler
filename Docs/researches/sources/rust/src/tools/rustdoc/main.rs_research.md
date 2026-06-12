# Research: sources/rust/src/tools/rustdoc/main.rs

## Purpose

Minimal binary entry point for the rustdoc tool wrapper.

## Important APIs and Data Structures

Uses `#![feature(rustc_private)]`, imports `std::process::ExitCode`, and defines `main() -> ExitCode` that delegates directly to `rustdoc::main()`.

## Control Flow

Runtime control flow is a single call into librustdoc; all substantive argument parsing, documentation generation, and diagnostics are owned by the `rustdoc` crate.

## Dependencies

Depends on nightly/private rustc linkage behavior and the local `rustdoc` library crate.

## Integration Points

Integrated by `Cargo.toml` as `rustdoc_tool_binary`, serving as a thin executable shell around librustdoc.

## Risks

Risks are limited to feature-gate/linkage changes and return-code propagation from `rustdoc::main`.

## Test and Build Signals

Signals are successful compilation with the required nightly context and correct exit status when invoking rustdoc commands.
