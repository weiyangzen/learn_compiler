# Research: sources/rust-clippy/tests/ui/derivable_impls.rs

## Purpose

`sources/rust-clippy/tests/ui/derivable_impls.rs` is the broad fixture for `derivable_impls`, finding manual `Default`, `Clone`, `Copy`, `Hash`, `PartialEq`, and related impls that could be derived.

## Important APIs/Data Structures

Important constructs in this fixture include many structs/enums, generic parameters, lifetimes, arrays, `HashMap`, const trait impls, default enum variants, and manual trait impl bodies. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file declares positive and negative manual impl patterns, including fields that are or are not derivable, to verify Clippy emits derive suggestions only when the manual implementation is equivalent. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for the lint behavior encoded by this compile-test fixture. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
