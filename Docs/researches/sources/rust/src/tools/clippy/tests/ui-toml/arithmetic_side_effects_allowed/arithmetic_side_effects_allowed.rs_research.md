# Research: sources/rust/src/tools/clippy/tests/ui-toml/arithmetic_side_effects_allowed/arithmetic_side_effects_allowed.rs

## Purpose
This Rust file is a UI test input paired with a Clippy TOML configuration fixture. Its declarations and expressions are selected to demonstrate how the configured lint should report. The file has 128 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn add`, `fn neg`, `fn lhs_and_rhs_are_equal`, `fn lhs_is_different`, `fn rhs_is_different`, `fn unary`, `fn main`, `macro create`. Notable attributes/features include `#![warn(clippy::arithmetic_side_effects)]`, `#![allow(clippy::unnecessary_literal_unwrap)]`, `#[allow(clippy::arithmetic_side_effects)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `use core::ops::{Add, Neg}`.

## Integration Points
Integrated by UI tests that pair Rust inputs with nearby `clippy.toml` files to validate configuration-sensitive linting.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from UI tests that compile the Rust input with the nearby TOML config and compare expected diagnostics.
