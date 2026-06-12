# Research: sources/rust/src/tools/clippy/tests/ui/crate_level_checks/no_std_swap.rs
## Purpose
This file is a Clippy UI test fixture centered on the `no_std_swap` scenario under `no_std` constraints. It contains 14 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `core::panic::PanicInfo`
- crate-level `#![no_std]`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- crate attribute `#![no_std]`
- crate attribute `#![crate_type = "lib"]`
- 1 inline diagnostic expectation anchor(s)

