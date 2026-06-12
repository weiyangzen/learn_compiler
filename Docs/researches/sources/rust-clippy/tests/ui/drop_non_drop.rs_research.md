# Research: sources/rust-clippy/tests/ui/drop_non_drop.rs

## Purpose

`sources/rust-clippy/tests/ui/drop_non_drop.rs` covers `drop_non_drop`, warning when `std::mem::drop` is called on values that do not implement `Drop` and therefore only shorten lifetimes.

## Important APIs/Data Structures

Important constructs in this fixture include plain structs/enums, `Drop` impls, `Copy` values, generic values, references, `ManuallyDrop`, and explicit `drop` calls. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the test invokes `drop` on multiple value categories and annotates calls where no destructor exists, leaving types with real destructors or meaningful ownership effects unmarked. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::drop_non_drop`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
