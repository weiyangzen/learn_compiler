# Research: sources/rust-clippy/tests/ui/field_scoped_visibility_modifiers.rs

## Purpose

`sources/rust-clippy/tests/ui/field_scoped_visibility_modifiers.rs` tests `field_scoped_visibility_modifiers`, discouraging scoped visibility such as `pub(crate)` on fields.

## Important APIs/Data Structures

Important constructs in this fixture include struct fields with `pub`, `pub(crate)`, `pub(super)`, `pub(in path)`, modules with similar visibility, and `pub(self)` controls. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture puts scoped visibility on fields inside a public module and marks field-specific cases while leaving module visibility or allowed self visibility alone. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::field_scoped_visibility_modifiers`, `clippy::needless_pub_self`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
