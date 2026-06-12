# Research: sources/rust/tests/ui/extern/auxiliary/extern_calling_convention.rs

## Purpose
This report covers only the listed source file. The file provides an auxiliary function with target-specific ABI for calling convention tests.

## Important APIs/Data Structures
Key source-level items detected:
- `pub extern "win64" fn foo(a: isize, b: isize, c: isize, d: isize) {`
- `pub extern "C" fn foo(a: isize, b: isize, c: isize, d: isize) {`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- The file integrates with the UI suite by being compiled directly and matching the resulting success or diagnostic output.

## Risks
- Calling-convention coverage is target-specific and may be skipped or behave differently outside the intended architecture.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
