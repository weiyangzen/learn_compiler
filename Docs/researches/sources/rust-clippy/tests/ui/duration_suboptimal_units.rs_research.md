# Research: sources/rust-clippy/tests/ui/duration_suboptimal_units.rs

## Purpose

`sources/rust-clippy/tests/ui/duration_suboptimal_units.rs` tests duration-unit lints that prefer larger constructors such as seconds or minutes over large millisecond/microsecond/nanosecond counts.

## Important APIs/Data Structures

Important constructs in this fixture include `std::time::Duration`, constructor methods like `from_millis`, `from_micros`, and `from_nanos`, constants, and arithmetic-free literal arguments. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

`main` constructs durations with values that cross unit boundaries and marks those where Clippy should suggest a clearer unit. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::duration_suboptimal_units`, `clippy::msrv`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
