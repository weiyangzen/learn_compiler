# Research: sources/rust-clippy/tests/ui/default_constructed_unit_structs.rs

## Purpose

`sources/rust-clippy/tests/ui/default_constructed_unit_structs.rs` validates `default_constructed_unit_structs`, ensuring Clippy warns when unit structs are constructed through `Default::default()` instead of the direct unit value while leaving tuple, normal, generic, and associated-function cases alone.

## Important APIs/Data Structures

Important constructs in this fixture include `UnitStruct`, `TupleStruct`, `NormalStruct`, `NonDefaultStruct`, `PhantomData`, inherent `new` methods, `Default` derives, and explicit `Default` impls. These are the values, items, attributes, or documentation inputs that the lint must classify correctly.

## Control Flow

the file builds a set of struct shapes, calls default constructors from inherent methods and `main`, annotates only unit-struct default calls with `//~^ default_constructed_unit_structs`, and keeps non-unit or intentionally different defaults as negative controls. The compile-test control flow is intentionally small: item declarations and helper calls create positive and negative lint sites, and annotated comments identify the expected diagnostics.

## Dependencies

The fixture depends on the Rust standard library unless the source declares otherwise. The expected `//~` comments are the main diagnostic oracle.

## Integration Points

This file integrates with Clippy's UI compile-test suite as a targeted fixture for `clippy::default_constructed_unit_structs`. The report path mirrors the source path under `Docs/researches`, and the source's inline `//~` annotations define the expected stderr matching points.

## Risks

The primary maintenance risk is diagnostic drift: small changes in lint span selection, suggestion applicability, MSRV gating, macro expansion handling, or standard-library path resolution can require updating this fixture. Because this is a UI test, false positives in negative-control examples are as important as missing diagnostics in annotated positive examples.

## Test/Build Signals

Build signal is successful compilation under Clippy's UI test harness with the file's crate attributes and compile-test directives honored. Test signal is exact agreement between emitted diagnostics and the inline annotations or companion stderr/fixed files when present.
