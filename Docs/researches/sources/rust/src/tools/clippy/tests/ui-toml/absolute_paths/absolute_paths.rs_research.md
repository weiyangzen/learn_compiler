# Research: sources/rust/src/tools/clippy/tests/ui-toml/absolute_paths/absolute_paths.rs

## Purpose
This Rust file is a UI test input paired with a Clippy TOML configuration fixture. Its declarations and expressions are selected to demonstrate how the configured lint should report. The file has 123 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn main`, `fn fmt`, `fn f`, `struct S`, `struct X`, `mod m1`, `mod m2`. Notable attributes/features include `#![deny(clippy::absolute_paths)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The file imports `extern crate proc_macros`, `use proc_macros::{external, inline_macros, with_span}`, `use core::fmt`, `use core::marker::PhantomData`.

## Integration Points
Integrated by UI tests that pair Rust inputs with nearby `clippy.toml` files to validate configuration-sensitive linting.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from UI tests that compile the Rust input with the nearby TOML config and compare expected diagnostics.
