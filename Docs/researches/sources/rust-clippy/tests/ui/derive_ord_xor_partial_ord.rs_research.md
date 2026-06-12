# Research: sources/rust-clippy/tests/ui/derive_ord_xor_partial_ord.rs

## Purpose

`sources/rust-clippy/tests/ui/derive_ord_xor_partial_ord.rs` validates `derive_ord_xor_partial_ord`, warning when `Ord` is derived but the matching `PartialOrd` implementation is manual.

## Important APIs/Data Structures

Important constructs in this fixture include types deriving `Ord`, `PartialEq`, and `Eq`, manual `PartialOrd` impls with explicit type parameters, generic structs, and `Ordering`. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file alternates between deriving both ordering traits and deriving only `Ord` plus manual `PartialOrd`, with `#[expect]` examples to confirm lint-level handling. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::derive_ord_xor_partial_ord`, `clippy::unnecessary_wraps`, `clippy::non_canonical_partial_ord_impl`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
