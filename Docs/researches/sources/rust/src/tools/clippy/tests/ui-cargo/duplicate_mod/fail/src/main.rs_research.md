# Research: sources/rust/src/tools/clippy/tests/ui-cargo/duplicate_mod/fail/src/main.rs

## Purpose
This file provides cargo-clippy frontend that launches cargo with clippy-driver as workspace wrapper. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 26 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn main`, `mod a`, `mod b`, `mod b2`, `mod c`, `mod c2`, `mod c3`, `mod from_other_module`, `mod other_module`, `mod d`, `mod d2`, `mod d3`, and additional helpers. Notable attributes/features include `#[expect(clippy::duplicate_mod)]`, `#[allow(clippy::duplicate_mod)]`.

## Control Flow
entry starts at `main`, then delegates to helper functions or harness macros after setting up arguments, attributes, or fixture state.

## Dependencies
The fixture intentionally minimizes imports; its dependencies are mainly the Rust standard/prelude items and the surrounding Cargo.toml when present.

## Integration Points
Integrated by the cargo UI test harness, which builds the surrounding fixture crate and checks lint diagnostics or reference output.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; small fixture edits can change expected diagnostics and require reference updates.

## Test/Build Signals
Signals come from the Clippy UI-cargo suite: the fixture is built with cargo, then diagnostics and generated reference files determine pass/fail.
