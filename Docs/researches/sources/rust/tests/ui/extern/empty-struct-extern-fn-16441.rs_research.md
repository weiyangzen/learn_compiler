# Research: sources/rust/tests/ui/extern/empty-struct-extern-fn-16441.rs

## Purpose
This report covers only the listed source file. The file regresses an ICE around extern C functions accepting an empty struct.

## Important APIs/Data Structures
Key source-level items detected:
- `struct Empty;`
- `extern "C" fn ice(_a: Empty) {}`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.

## Test/Build Signals
- //@ run-pass
- #![allow(dead_code)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
