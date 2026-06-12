# Research: sources/rust-clippy/tests/ui/deprecated.rs

## Purpose

`sources/rust-clippy/tests/ui/deprecated.rs` is the generated UI fixture ensuring deprecated Clippy lint names still produce the expected deprecation or rename diagnostics.

## Important APIs/Data Structures

Important constructs in this fixture include crate-level `#![warn(clippy::...)]` attributes for removed or renamed lint names and a minimal `main`. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

compilation reads the lint attributes before item checking; each deprecated lint name is annotated with an expected rustc/Clippy error message. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::assign_ops`, `clippy::extend_from_slice`, `clippy::match_on_vec_items`, `clippy::misaligned_transmute`, `clippy::option_map_or_err_ok`, `clippy::pub_enum_variant_names`, `clippy::range_step_by_zero`, `clippy::regex_macro`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
