# Research: sources/rust/src/tools/clippy/tests/ui/cmp_owned/comparison_flip.rs
## Purpose
This file is a Clippy UI test fixture centered on the `comparison_flip` scenario. It contains 29 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `fmt`, `eq`
- structs: `Foo`
- impl targets: `Foo`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::fmt::{self, Display}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- 2 inline diagnostic expectation anchor(s)

