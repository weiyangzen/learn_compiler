# Research: sources/rust-clippy/tests/ui/eq_op.rs

## Purpose

`sources/rust-clippy/tests/ui/eq_op.rs` covers `eq_op`, warning on equal operands in comparisons and arithmetic/logical expressions.

## Important APIs/Data Structures

Important constructs in this fixture include binary operators, constants, variables, paths, arrays, macro expansions, and comparison expressions. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture writes expressions such as `x == x` and `a - a`, annotating obvious duplicate operands while preserving cases with side effects or distinct values. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::eq_op`, `clippy::double_parens`, `clippy::identity_op`, `clippy::nonminimal_bool`, `clippy::suspicious_xor_used_as_pow`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
