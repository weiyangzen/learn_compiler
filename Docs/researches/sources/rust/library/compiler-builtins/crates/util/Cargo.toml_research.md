# Research: sources/rust/library/compiler-builtins/crates/util/Cargo.toml

## Purpose

This manifest defines a private utility CLI for evaluating operations and printing float classifications.

## Important APIs/Data Structures

Dependencies include `cfg-if`, `libm`, `libm-macros`, `libm-test`, optional `musl-math-sys`, and optional `rug`. Features coordinate `build-musl`, `build-mpfr`, and `unstable-float` support.

## Control Flow

Default features enable musl and MPFR baselines plus unstable float support. The build script emits libm configuration cfgs before compiling `src/main.rs`.

## Dependencies

The crate depends on operation metadata and test traits from `libm-test`, macro expansion from `libm-macros`, optional musl wrappers, and optional Rug parsing for f128/f16 paths.

## Integration Points

It integrates as a developer-facing executable for quick operation evaluation and input inspection.

## Risks

Feature mismatches can make bases unavailable at runtime or make f16/f128 parsing impossible. Optional dependency coordination must stay aligned with `libm-test`.

## Test/Build Signals

Signals are successful `cargo run -p util -- print ...` and `cargo run -p util -- eval ...` commands under the relevant features.
