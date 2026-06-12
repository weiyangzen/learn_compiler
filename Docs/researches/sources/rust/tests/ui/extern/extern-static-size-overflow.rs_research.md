# Research: sources/rust/tests/ui/extern/extern-static-size-overflow.rs

## Purpose
This report covers only the listed source file. The file checks object-size limits for oversized extern static declarations.

## Important APIs/Data Structures
Key source-level items detected:
- `struct ReallyBig {`
- `const fn max_size() -> usize {`
- `static FOO: [u8; 1];`
- `static BAR: [u8; max_size() - 1];`
- `static BAZ: [u8; max_size()]; //~ ERROR extern static is too large`
- `static UWU: [usize; usize::MAX]; //~ ERROR extern static is too large`
- `static A: ReallyBig; //~ ERROR extern static is too large`
- `fn main() {}`
Expected diagnostic markers include:
- `static BAZ: [u8; max_size()]; //~ ERROR extern static is too large`
- `static UWU: [usize; usize::MAX]; //~ ERROR extern static is too large`
- `static A: ReallyBig; //~ ERROR extern static is too large`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (3 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=3, warnings=0, notes/help=0.
