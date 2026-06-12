# Research: sources/rust-clippy/tests/ui/floating_point_log.rs

## Purpose

`sources/rust-clippy/tests/ui/floating_point_log.rs` covers `suboptimal_flops` and `imprecise_flops` for logarithm APIs such as `log(2)`, `log(10)`, `log(e)`, and `ln(1+x)` patterns.

## Important APIs/Data Structures

Important constructs in this fixture include `f32`/`f64`, constants `TWO` and `E`, `.log`, `.log2`, `.log10`, `.ln`, casts, custom `MyLog` trait, and helper functions. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test groups base-log simplifications, `ln_1p`-style precision cases, and custom trait methods so Clippy only lints inherent float methods. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::double_parens`, `clippy::unnecessary_cast`, `clippy::suboptimal_flops`, `clippy::imprecise_flops`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
