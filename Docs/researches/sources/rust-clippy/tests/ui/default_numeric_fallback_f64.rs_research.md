# Research: sources/rust-clippy/tests/ui/default_numeric_fallback_f64.rs

## Purpose

`sources/rust-clippy/tests/ui/default_numeric_fallback_f64.rs` covers `default_numeric_fallback` for unsuffixed floating literals whose inferred type falls back to `f64`.

## Important APIs/Data Structures

Important constructs in this fixture include modules for basic expressions, constants, returns, concrete and generic arguments, struct fields, arrays, matches, closures, macros, and proc-macro expansions. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test arranges many contexts where unsuffixed floats are either fallback-typed or constrained by surrounding types, marking fallback cases while suppressing unrelated style lints. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::default_numeric_fallback`, `clippy::never_loop`, `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::branches_sharing_code`, `clippy::match_single_binding`, `clippy::let_unit_value`, `clippy::let_with_type_underscore`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
