# Research: sources/rust/tests/ui/extern/auxiliary/fat_drop.rs

## Purpose
This report covers only the listed source file. The file provides an unsized type with Drop and a global dropped flag for fat pointer drop tests.

## Important APIs/Data Structures
Key source-level items detected:
- `pub static mut DROPPED: bool = false;`
- `pub struct S {`
- `impl Drop for S {`
- `fn drop(&mut self) {`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- The file integrates with the UI suite by being compiled directly and matching the resulting success or diagnostic output.

## Risks
- The main risk is accidental broadening or narrowing of the compiler behavior this small regression test is pinning down.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
