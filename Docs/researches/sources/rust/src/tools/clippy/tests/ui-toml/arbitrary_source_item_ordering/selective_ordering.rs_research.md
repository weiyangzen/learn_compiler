# Research: sources/rust/src/tools/clippy/tests/ui-toml/arbitrary_source_item_ordering/selective_ordering.rs

## Purpose
This Rust file is a UI test input paired with a Clippy TOML configuration fixture. Its declarations and expressions are selected to demonstrate how the configured lint should report. The file has 54 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn main`, `fn before_main`, `struct Ordered`, `struct Unordered`, `struct OrderedChecked`, `struct UnorderedChecked`, `mod test`. Notable attributes/features include `#![allow(dead_code)]`, `#![deny(clippy::arbitrary_source_item_ordering)]`, `#[allow(clippy::arbitrary_source_item_ordering)]`, `#[allow(clippy::arbitrary_source_item_ordering)]`, `#[deny(clippy::arbitrary_source_item_ordering)]`, `#[deny(clippy::arbitrary_source_item_ordering)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The fixture intentionally minimizes imports; its dependencies are mainly the Rust standard/prelude items and the surrounding Cargo.toml when present.

## Integration Points
Integrated by UI tests that pair Rust inputs with nearby `clippy.toml` files to validate configuration-sensitive linting.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from UI tests that compile the Rust input with the nearby TOML config and compare expected diagnostics.
