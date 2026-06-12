# Research: sources/rust-clippy/tests/ui/floating_point_abs.rs

## Purpose

`sources/rust-clippy/tests/ui/floating_point_abs.rs` tests `suboptimal_flops` detection for hand-written absolute-value logic.

## Important APIs/Data Structures

Important constructs in this fixture include `f64` parameters, structs with float fields, `if` expressions comparing to zero, unary negation, const functions, and fake negative-abs variants. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture defines many functions returning `num` or `-num` based on sign and annotates runtime cases that should use `.abs()` while skipping const contexts. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::suboptimal_flops`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
