# Research: sources/rust/tests/ui/extern/issue-1251.rs

## Purpose
This report covers only the listed source file. The file build-pass coverage for public foreign functions inside a nested module.

## Important APIs/Data Structures
Key source-level items detected:
- `mod rustrt {`
- `pub fn rust_get_test_int() -> isize;`
- `pub fn main() {}`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: build-pass.

## Risks
- The main risk is accidental broadening or narrowing of the compiler behavior this small regression test is pinning down.

## Test/Build Signals
- //@ build-pass
- #![allow(unused_attributes)]
- #![allow(dead_code)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
