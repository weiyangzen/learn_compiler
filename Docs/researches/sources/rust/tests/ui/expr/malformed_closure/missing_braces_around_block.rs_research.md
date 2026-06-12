# Research: sources/rust/tests/ui/expr/malformed_closure/missing_braces_around_block.rs

## Purpose
This report covers only the listed source file. The file ensures closure statement bodies require braces and do not over-recover near semicolons.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
Expected diagnostic markers include:
- `//~^ ERROR: closure bodies that contain statements must be surrounded by braces`
- `//~^ ERROR: closure bodies that contain statements must be surrounded by braces`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is a closure-like expression in a call or binding; rustc must recover enough syntax to emit the expected targeted error.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: run-rustfix.
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Parser recovery can easily produce extra diagnostics, so the risk is both missing the intended error and emitting too many follow-on errors.

## Test/Build Signals
- //@ run-rustfix
- Diagnostic markers counted in source: errors/explicit error text=2, warnings=0, notes/help=0.
