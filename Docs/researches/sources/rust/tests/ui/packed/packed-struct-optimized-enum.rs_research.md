# Research: sources/rust/tests/ui/packed/packed-struct-optimized-enum.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: This can fail if rustc and LLVM disagree on the size of a type. In this case, `Option<Packed<(&(), u32)>>` was erroneously not marked as packed despite needing alignment `1` and containing

## Important APIs/Data Structures
- Functions: `clone`, `sanity_check_size`, `main`.
- Structs: `Packed`.
- Type aliases: `PackedRefAndBool`.
- Impl blocks under test: `impl Copy for Packed<T>`, `impl Clone for Packed<T>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Standard/core library touchpoints include `std::mem`, `Option`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
