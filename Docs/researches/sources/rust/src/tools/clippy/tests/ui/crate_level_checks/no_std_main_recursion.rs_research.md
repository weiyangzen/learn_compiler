# Research: sources/rust/src/tools/clippy/tests/ui/crate_level_checks/no_std_main_recursion.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::main_recursion` under `no_std` constraints. It contains 13 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `panic`
- lint attribute surface: `warn(clippy::main_recursion)`, `allow(unconditional_recursion)`

## Control Flow
- `loop` constructs

## Dependencies
- crate-level `#![no_std]`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::main_recursion`.

## Risks
- The reduced runtime environment limits available APIs and may require explicit `core`, allocator, or panic setup.

## Test/Build Signals
- compiletest directive `@check-pass`
- compiletest directive `@compile-flags: -Cpanic=abort`
- crate attribute `#![no_std]`

