# Research: sources/rust/src/tools/clippy/tests/ui/collapsible_if.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::assertions_on_constants`, `clippy::equatable_if_let`, `clippy::needless_ifs`, `clippy::nonminimal_bool`, `clippy::eq_op`, `... (2 more)`. It contains 212 line(s) and 12 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `truth`, `layout_check`, `issue13365`, `issue14722`, `issue14799`, `in_parens`, `in_brackets`
- lint attribute surface: `allow(clippy::assertions_on_constants, clippy::equatable_if_let, clippy::needless_ifs, clippy::nonminimal_bool)`, `warn(clippy::collapsible_if)`

## Control Flow
- `if`/`else` branching
- `if let` pattern checks
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::assertions_on_constants`, `clippy::equatable_if_let`, `clippy::needless_ifs`, `clippy::nonminimal_bool`, `clippy::eq_op`, `clippy::redundant_pattern_matching`, `... (1 more)`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    clippy::assertions_on_constants,
    clippy::equatable_if_let,
    clippy::needless_ifs,
    clippy::nonminimal_bool,
    clippy::eq_op,
    clippy::redundant_pattern_matching
)]`
- 12 inline diagnostic expectation anchor(s)

