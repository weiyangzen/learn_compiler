# Research: sources/rust/src/tools/clippy/tests/ui-cargo/feature_name/fail/src/main.rs

## Purpose
This file provides cargo-clippy frontend that launches cargo with clippy-driver as workspace wrapper. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 6 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn main`. Notable attributes/features include `#![warn(clippy::redundant_feature_names)]`, `#![warn(clippy::negative_feature_names)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The fixture intentionally minimizes imports; its dependencies are mainly the Rust standard/prelude items and the surrounding Cargo.toml when present.

## Integration Points
Integrated by the cargo UI test harness, which builds the surrounding fixture crate and checks lint diagnostics or reference output.

## Risks
small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the Clippy UI-cargo suite: the fixture is built with cargo, then diagnostics and generated reference files determine pass/fail.
