# Research: sources/rust/src/tools/clippy/tests/ui/crashes/unreachable-array-or-slice.rs
## Purpose
This file is a Clippy crash-regression fixture centered on the `unreachable-array-or-slice` scenario. It contains 9 line(s) and 1 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- structs: `Foo`

## Control Flow
- `match` arm selection
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- 1 inline diagnostic expectation anchor(s)

