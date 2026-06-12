# Research: sources/rust/tests/ui/overloaded/overloaded-calls-simple.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `S1`, `S2`, `S3`.
- Type aliases: `Output`.
- Impl blocks under test: `impl FnMut<(i32,)> for S1`, `impl FnOnce<(i32,)> for S1`, `impl Fn<(i32,)> for S2`, `impl FnMut<(i32,)> for S2`, `impl FnOnce<(i32,)> for S2`, `impl FnOnce<(i32,i32)> for S3`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Unstable features enabled: `unboxed_closures, fn_traits`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
