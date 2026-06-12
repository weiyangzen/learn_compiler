# Research: sources/rust/tests/ui/extern/extern-fn-pointer-clone-copy.rs

## Purpose
This report covers only the listed source file. The file checks that structs containing Rust and extern function pointer fields can derive Copy and Clone.

## Important APIs/Data Structures
Key source-level items detected:
- `struct Functions {`
- `pub fn main() {}`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: check-pass.

## Risks
- The main risk is accidental broadening or narrowing of the compiler behavior this small regression test is pinning down.

## Test/Build Signals
- //@ check-pass
- #![allow(dead_code)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
