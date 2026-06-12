# Research: sources/rust/tests/ui/packed/packed-struct-drop-aligned.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that a coroutine drop function moves a value from a packed struct to a separate local before dropping it. We move out the first field to generate and open drop for the second field.

## Important APIs/Data Structures
- Functions: `check_align`, `drop`, `main`.
- Structs: `Aligned`, `NotCopy`, `Packed`.
- Impl blocks under test: `impl Drop for Aligned<'a>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::cell::Cell`, `std::mem`, `std::ops::Coroutine`, `std::pin::Pin`.
- Unstable features enabled: `coroutines, stmt_expr_attributes`, `coroutine_trait`.
- Standard/core library touchpoints include `std::mem`, `Pin`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
