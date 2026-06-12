# Research: sources/rust/src/tools/clippy/tests/ui/collapsible_match_fixable.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::collapsible_match`, `clippy::single_match`, `clippy::redundant_guards`. It contains 47 line(s) and 4 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `issue16558`, `issue16875`
- lint attribute surface: `warn(clippy::collapsible_match)`, `allow(clippy::single_match, clippy::redundant_guards)`

## Control Flow
- `if`/`else` branching
- `match` arm selection
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::collapsible_match`, `clippy::single_match`, `clippy::redundant_guards`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::collapsible_match)]`
- crate attribute `#![allow(clippy::single_match, clippy::redundant_guards)]`
- 4 inline diagnostic expectation anchor(s)

