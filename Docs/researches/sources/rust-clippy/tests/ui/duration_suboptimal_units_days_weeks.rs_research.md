# Research: sources/rust-clippy/tests/ui/duration_suboptimal_units_days_weeks.rs

## Purpose

`sources/rust-clippy/tests/ui/duration_suboptimal_units_days_weeks.rs` extends duration-unit testing to day and week-sized constants.

## Important APIs/Data Structures

Important constructs in this fixture include `Duration` constructors with second counts, constants for days/weeks, and literal expressions. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture uses large second counts that are exactly expressible as days or weeks and checks the lint's higher-unit suggestions. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::duration_suboptimal_units`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
