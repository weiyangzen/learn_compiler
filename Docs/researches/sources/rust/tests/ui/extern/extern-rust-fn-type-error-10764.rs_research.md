# Research: sources/rust/tests/ui/extern/extern-rust-fn-type-error-10764.rs

## Purpose
This report covers only the listed source file. The file checks type mismatch between extern Rust and extern C function pointers.

## Important APIs/Data Structures
Key source-level items detected:
- `fn f(_: extern "Rust" fn()) {}`
- `extern "C" fn bar() {}`
- `fn main() { f(bar) }`
Expected diagnostic markers include:
- `//~^ ERROR mismatched types`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
