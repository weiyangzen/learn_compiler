# Research: sources/rust-clippy/tests/ui/explicit_iter_loop.rs

## Purpose

`sources/rust-clippy/tests/ui/explicit_iter_loop.rs` tests `explicit_iter_loop`, preferring `for x in &container` over `container.iter()` where appropriate.

## Important APIs/Data Structures

Important constructs in this fixture include containers, `.iter()`, `.iter_mut()`, references, arrays, maps, and loop patterns. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file writes explicit iterator-method loop heads and marks those that can use reference iteration without changing semantics. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::explicit_iter_loop`, `clippy::linkedlist`, `clippy::similar_names`, `clippy::needless_borrow`, `clippy::deref_addrof`, `clippy::unnecessary_mut_passed`, `clippy::msrv`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
