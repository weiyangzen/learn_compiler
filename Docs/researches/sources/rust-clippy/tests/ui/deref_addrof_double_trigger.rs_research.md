# Research: sources/rust-clippy/tests/ui/deref_addrof_double_trigger.rs

## Purpose

`sources/rust-clippy/tests/ui/deref_addrof_double_trigger.rs` checks that `deref_addrof` suggestions can expose a second linting opportunity, so the fixture is intentionally not rustfixable in one pass.

## Important APIs/Data Structures

Important constructs in this fixture include nested expressions such as `**&&a`, mutable reference patterns, and local blocks. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

`main` contains nested deref/address pairs where the first suggested simplification would still contain `*&`, validating diagnostic behavior without requiring a single-pass rustfix result. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle. `//@no-rustfix` means suggestions are intentionally not validated as one-step machine fixes.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::deref_addrof`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
