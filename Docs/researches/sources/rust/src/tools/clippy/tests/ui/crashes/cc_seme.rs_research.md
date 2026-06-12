# Research: sources/rust/src/tools/clippy/tests/ui/crashes/cc_seme.rs
## Purpose
This file is a Clippy crash-regression fixture centered on the `cc_seme` scenario. It contains 26 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `foo`
- structs: `Test`
- enums: `Baz`

## Control Flow
- `match` arm selection
- `for` iteration
- `let` bindings and local expression probes

## Dependencies
- import `Baz::*`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`

