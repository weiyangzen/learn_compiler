# Research: sources/rust-clippy/tests/ui/diverging_sub_expression.rs

## Purpose

`sources/rust-clippy/tests/ui/diverging_sub_expression.rs` covers `diverging_sub_expression`, warning when a diverging expression like `return`, `break`, `panic!`, or `loop {}` appears inside a larger expression where later operands are unreachable.

## Important APIs/Data Structures

Important constructs in this fixture include control-flow constructs, macros, `Option`/`Result` style expressions, binary expressions, arrays, tuples, function calls, and blocks. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the fixture nests diverging forms in many expression positions and marks only the sub-expression cases where the surrounding expression is misleading or unreachable. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::diverging_sub_expression`, `clippy::match_same_arms`, `clippy::overly_complex_bool_expr`, `clippy::nonminimal_bool`, `clippy::empty_loop`, `clippy::unnecessary_operation`, `clippy::short_circuit_statement`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
