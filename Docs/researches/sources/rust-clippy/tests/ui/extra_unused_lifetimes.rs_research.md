# Research: sources/rust-clippy/tests/ui/extra_unused_lifetimes.rs

## Purpose

`sources/rust-clippy/tests/ui/extra_unused_lifetimes.rs` covers `extra_unused_lifetimes`, warning on lifetime parameters declared but not used meaningfully.

## Important APIs/Data Structures

Important constructs in this fixture include functions, impls, traits, structs, where clauses, higher-ranked bounds, and explicit lifetime lists. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture declares items with extra lifetime parameters and controls where lifetimes are used in types or bounds. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macro_derive.rs, proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::needless_lifetimes`, `clippy::needless_pass_by_value`, `clippy::needless_arbitrary_self_type`, `clippy::extra_unused_lifetimes`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
