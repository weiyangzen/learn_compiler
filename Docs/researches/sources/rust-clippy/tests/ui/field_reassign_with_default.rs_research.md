# Research: sources/rust-clippy/tests/ui/field_reassign_with_default.rs

## Purpose

`sources/rust-clippy/tests/ui/field_reassign_with_default.rs` covers `field_reassign_with_default`, suggesting struct update syntax instead of creating a default value and then assigning fields.

## Important APIs/Data Structures

Important constructs in this fixture include derived and manual `Default` structs, field assignments, side-effecting constructors, macros, closures, tuples, and proc-macro derives. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

`main` and helpers create default structs, mutate fields immediately or later, and mark only patterns that can be safely folded into a single initializer. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macro_derive.rs, proc_macros.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::field_reassign_with_default`, `clippy::assigning_clones`, `clippy::redundant_closure_call`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
