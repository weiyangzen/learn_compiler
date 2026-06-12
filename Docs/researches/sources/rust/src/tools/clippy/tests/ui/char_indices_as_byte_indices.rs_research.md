# Research: sources/rust/src/tools/clippy/tests/ui/char_indices_as_byte_indices.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::char_indices_as_byte_indices`. It contains 64 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `use_index`, `bad`, `good`, `main`
- traits: `StrExt`, `prim`
- impl targets: `str`
- lint attribute surface: `warn(clippy::char_indices_as_byte_indices)`, `allow(clippy::char_indices_as_byte_indices)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::char_indices_as_byte_indices`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::char_indices_as_byte_indices)]`
- 7 inline diagnostic expectation anchor(s)

