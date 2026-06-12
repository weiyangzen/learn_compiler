# Research: sources/rust/src/tools/clippy/tests/ui-toml/arbitrary_source_item_ordering/ordering_mixed_var_1.rs

## Purpose
This Rust file is a UI test input paired with a Clippy TOML configuration fixture. Its declarations and expressions are selected to demonstrate how the configured lint should report. The file has 182 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn clone_self`, `fn default`, `fn clone`, `fn a`, `fn c`, `fn b`, `fn main`, `struct StructOrdered`, `struct StructUnordered`, `struct StructUnorderedGeneric`, `struct ZisShouldBeBeforeZeMainFn`, `enum EnumOrdered`, and additional helpers. Notable attributes/features include `#![allow(dead_code)]`, `#![warn(clippy::arbitrary_source_item_ordering)]`, `#[allow(clippy::arbitrary_source_item_ordering)]`, `#[cfg(test)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `use std::rc::{Rc, Weak}`, `use std::sync::{Arc, Barrier, RwLock}`.

## Integration Points
Integrated by UI tests that pair Rust inputs with nearby `clippy.toml` files to validate configuration-sensitive linting.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from UI tests that compile the Rust input with the nearby TOML config and compare expected diagnostics.
