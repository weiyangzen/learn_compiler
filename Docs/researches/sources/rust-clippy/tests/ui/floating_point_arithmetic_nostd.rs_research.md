# Research: sources/rust-clippy/tests/ui/floating_point_arithmetic_nostd.rs

## Purpose

`sources/rust-clippy/tests/ui/floating_point_arithmetic_nostd.rs` ensures floating-point operation suggestions are suppressed in `#![no_std]` when the recommended inherent methods are unavailable.

## Important APIs/Data Structures

Important constructs in this fixture include no-std crate type, `imprecise_flops`, `suboptimal_flops`, `f64` arithmetic, hand-written abs, and a C-style `main`. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file is `check-pass`; it contains patterns normally linted for `mul_add` or `abs`, but no diagnostics should be emitted under no-std. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

`#![no_std]` is active, so dependencies are limited to `core`/`alloc` plus local runtime hooks where declared. It is marked `check-pass`, so the important signal is absence of diagnostics.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::imprecise_flops`, `clippy::suboptimal_flops`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
