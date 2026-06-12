# Research: sources/rust/tests/ui/extern/extern-mod-abi.rs

## Purpose
This report covers only the listed source file. The file minimal build/run coverage for a C ABI extern block declaration.

## Important APIs/Data Structures
Key source-level items detected:
- `fn pow(x: f64, y: f64) -> f64;`
- `pub fn main() {}`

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
