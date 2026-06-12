# Research: sources/rust/tests/ui/expr/malformed_closure/missing_block_in_fn_call.rs

## Purpose
This report covers only the listed source file. The file drives rustfix recovery for closure bodies with statements but missing braces inside a method call.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
- `fn foo() {}`
Expected diagnostic markers include:
- `let y = x; //~ ERROR expected expression, found \`let\` statement`
- `let _: () = foo; //~ ERROR mismatched types`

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
