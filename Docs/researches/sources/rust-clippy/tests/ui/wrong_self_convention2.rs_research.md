# Research: sources/rust-clippy/tests/ui/wrong_self_convention2.rs

## Purpose
Regression-focused convention cases for trait impls, static constructors, `from_be` naming, `Pin` receivers, and mutable `is_` controls.

## Important APIs/Data Structures
Primary lint: `clippy::wrong_self_convention`. Uses custom traits, `std::pin::Pin`, `Deref`, generic wrapper `CellLikeThing`, and modules named by issue numbers.

## Control Flow
Only methods where `self` is actually the receiver and name implies a different receiver are marked; trait-required impl methods and associated constructors are accepted.

## Dependencies
Depends on trait method origin, receiver naming, `Pin` special receivers, and Rust naming conventions.

## Integration Points
Complements the main file by ensuring Clippy does not lint methods constrained by external trait signatures or constructor patterns.

## Risks
False positives would pressure code to violate trait APIs or established standard-library-style names.

## Test/Build Signals
Expected diagnostics are limited to `from_be_self` and similar marked methods.
