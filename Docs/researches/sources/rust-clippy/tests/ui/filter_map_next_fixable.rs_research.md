# Research: sources/rust-clippy/tests/ui/filter_map_next_fixable.rs

## Purpose

`sources/rust-clippy/tests/ui/filter_map_next_fixable.rs` checks machine-applicable `filter_map_next` suggestions and MSRV gating for `Iterator::find_map`.

## Important APIs/Data Structures

Important constructs in this fixture include arrays, `.iter()`, parsing closures, `.filter_map(...).next()`, and `#[clippy::msrv]` attributes. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

`main` expects a fixable diagnostic, while separate functions with MSRV 1.29 and 1.30 verify the lint only suggests `find_map` once available. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::filter_map_next`, `clippy::msrv`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
