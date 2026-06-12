# Research: sources/rust/src/tools/clippy/tests/ui/crashes/auxiliary/use_self_macro.rs
## Purpose
This file is an auxiliary crate/module fixture used by neighboring Clippy UI crash tests centered on the `use_self_macro` scenario. It contains 15 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `func`
- macros/proc macros: `use_self`

## Control Flow
- `let` bindings and local expression probes

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Built as a helper crate/module for UI tests that declare it with an `aux-build` directive.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- No file-local compiletest directives were found; normal Clippy UI-test compilation and diagnostics are the signal.

