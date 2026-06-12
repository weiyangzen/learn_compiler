# Research: sources/rust/tests/ui/expr/malformed_closure/block_instead_of_closure_in_arg.rs

## Purpose
This report covers only the listed source file. The file checks diagnostics when a block is passed to an API expecting a closure argument.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
Expected diagnostic markers include:
- `Some(true).filter({ //~ ERROR expected a \`FnOnce(&bool)\` closure, found \`bool\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is a closure-like expression in a call or binding; rustc must recover enough syntax to emit the expected targeted error.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Parser recovery can easily produce extra diagnostics, so the risk is both missing the intended error and emitting too many follow-on errors.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
