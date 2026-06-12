# Research: sources/rust/src/tools/clippy/tests/ui/cfg_attr_rustfmt.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::deprecated_cfg_attr`. It contains 46 line(s) and 3 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `foo`, `skip_on_statements`, `main`, `f`, `msrv_1_29`, `msrv_1_30`
- traits: `Foo`
- lint attribute surface: `allow(unused, clippy::no_effect, clippy::unnecessary_operation)`, `warn(clippy::deprecated_cfg_attr)`

## Control Flow
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- unstable feature `stmt_expr_attributes`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::deprecated_cfg_attr`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Feature gates or revisions make the fixture sensitive to compiler configuration changes.

## Test/Build Signals
- crate attribute `#![feature(stmt_expr_attributes)]`
- crate attribute `#![allow(unused, clippy::no_effect, clippy::unnecessary_operation)]`
- crate attribute `#![warn(clippy::deprecated_cfg_attr)]`
- 3 inline diagnostic expectation anchor(s)

