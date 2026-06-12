# Research: sources/rust-clippy/tests/ui/double_parens.rs

## Purpose

`sources/rust-clippy/tests/ui/double_parens.rs` exercises `double_parens`, warning on unnecessary nested parentheses in expressions, patterns, and call arguments.

## Important APIs/Data Structures

Important constructs in this fixture include function calls, tuples, control-flow expressions, macro boundaries, casts, method calls, and attributes suppressing unrelated warnings. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture places `((...))` in many syntactic positions and marks only the pairs that are redundant rather than type-changing tuple syntax. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. Auxiliary compile-test crates: proc_macros.rs, proc_macro_derive.rs, macro_rules.rs. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::double_parens`, `clippy::eq_op`, `clippy::no_effect`, `clippy::unused_unit`, `clippy::unnecessary_cast`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
