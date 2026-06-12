# Research: sources/rust/src/tools/clippy/tests/ui/crashes/returns.rs
## Purpose
This file is a Clippy crash-regression fixture centered on the `returns` scenario. It contains 21 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `cfg_return`, `cfg_let_and_return`, `main`
- lint attribute surface: `deny(warnings)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- explicit return paths

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- compiletest directive `@ check-pass`

