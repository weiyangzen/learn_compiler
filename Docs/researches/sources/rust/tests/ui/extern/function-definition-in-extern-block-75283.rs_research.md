# Research: sources/rust/tests/ui/extern/function-definition-in-extern-block-75283.rs

## Purpose
This report covers only the listed source file. The file regresses diagnostics for a function body inside an extern block.

## Important APIs/Data Structures
Key source-level items detected:
- `fn lol() { //~ ERROR incorrect function inside \`extern\` block`
- `fn main() {}`
Expected diagnostic markers include:
- `fn lol() { //~ ERROR incorrect function inside \`extern\` block`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ reference: items.extern.fn.body
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
