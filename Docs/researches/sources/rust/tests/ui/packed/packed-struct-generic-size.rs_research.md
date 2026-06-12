# Research: sources/rust/tests/ui/packed/packed-struct-generic-size.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `P1`, `P2`, `P4C`.
- Macros: `check`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.

## Dependencies
- Imports include `std::mem`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
