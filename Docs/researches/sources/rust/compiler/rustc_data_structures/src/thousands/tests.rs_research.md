# Research: sources/rust/compiler/rustc_data_structures/src/thousands/tests.rs

## Purpose

This file tests underscore grouping for strings, signed and unsigned integers, and one-decimal floats.

## Important APIs/Data Structures

Tests directly call `format_with_underscores`, `usize_with_underscores`, `isize_with_underscores`, and `f64p1_with_underscores` from the parent module.

## Control Flow

Each test enumerates representative input-output pairs. The raw helper test covers leading minus signs, non-digit stops, and nonnumeric strings. Integer tests cover values below and above each grouping threshold. Float tests cover rounding and preservation of the fractional part.

## Dependencies

The module imports `super::*` and uses the standard `#[test]` harness.

## Integration Points

These tests are included by `thousands/mod.rs` under `#[cfg(test)]`, providing local regression coverage for compiler output formatting.

## Risks

The tests encode exact underscore placement and one-decimal float formatting. Changes to formatting policy, localization, or float rounding expectations will need deliberate test updates.

## Test/Build Signals

Passing tests signal that integer grouping, negative handling, and float formatting remain stable for the module's intended output style.
