# Research: sources/rust/tests/ui/extern/extern-ffi-fn-with-body.rs

## Purpose
This report covers only the listed source file. The file checks that foreign function declarations inside extern blocks cannot have bodies.

## Important APIs/Data Structures
Key source-level items detected:
- `fn foo() -> i32 { //~ ERROR incorrect function inside \`extern\` block`
- `extern "C" fn bar() -> i32 {`
- `fn main() {}`
Expected diagnostic markers include:
- `fn foo() -> i32 { //~ ERROR incorrect function inside \`extern\` block`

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
- //@ reference: items.fn.extern.intro
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
