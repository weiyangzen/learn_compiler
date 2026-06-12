# Research: sources/rust/src/tools/clippy/tests/ui/collapsible_else_if_unfixable.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::collapsible_else_if`. It contains 22 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `issue_13365`
- lint attribute surface: `warn(clippy::collapsible_else_if)`

## Control Flow
- `if`/`else` branching
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::collapsible_else_if`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix`
- crate attribute `#![warn(clippy::collapsible_else_if)]`
- 2 inline diagnostic expectation anchor(s)

