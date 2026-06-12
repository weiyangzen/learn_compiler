# Research: sources/rust-clippy/tests/ui/duplicated_attributes.rs

## Purpose

`sources/rust-clippy/tests/ui/duplicated_attributes.rs` checks `duplicated_attributes`, detecting repeated attributes on the same item.

## Important APIs/Data Structures

Important constructs in this fixture include derive/cfg/allow attributes, doc or lint attributes, modules/functions, and repeated attribute lists. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

items are decorated with duplicate and non-duplicate attributes so the early attribute pass can verify exact-path duplicate handling. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macro_attr.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::duplicated_attributes`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
