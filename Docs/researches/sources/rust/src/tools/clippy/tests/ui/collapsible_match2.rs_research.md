# Research: sources/rust/src/tools/clippy/tests/ui/collapsible_match2.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::collapsible_match`, `clippy::needless_return`, `clippy::no_effect`, `clippy::single_match`, `clippy::needless_borrow`. It contains 92 line(s) and 5 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `lint_cases`, `no_lint`, `make`, `foo`, `main`
- macros/proc macros: `mac`
- lint attribute surface: `warn(clippy::collapsible_match)`, `allow(clippy::needless_return, clippy::no_effect, clippy::single_match, clippy::needless_borrow)`

## Control Flow
- `if`/`else` branching
- `match` arm selection
- `for` iteration
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::collapsible_match`, `clippy::needless_return`, `clippy::no_effect`, `clippy::single_match`, `clippy::needless_borrow`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::collapsible_match)]`
- crate attribute `#![allow(
    clippy::needless_return,
    clippy::no_effect,
    clippy::single_match,
    clippy::needless_borrow
)]`
- 5 inline diagnostic expectation anchor(s)

