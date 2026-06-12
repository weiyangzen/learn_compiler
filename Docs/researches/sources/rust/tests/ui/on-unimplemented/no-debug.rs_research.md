# Research: sources/rust/tests/ui/on-unimplemented/no-debug.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Compiletest builds auxiliary crate(s): `no_debug.rs`.
- External crates referenced in source: `no_debug`.
- Imports include `no_debug::Bar`.

## Integration Points
- The `aux-build` directive connects this test to a sibling auxiliary file that must be compiled with compatible crate metadata.

## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- Auxiliary crate dependencies are declared with `aux-build`: `no_debug.rs`.
- Inline annotations expect diagnostics including `ERROR `Foo` doesn't implement `Debug``, `ERROR `Bar` doesn't implement `Debug``, `ERROR `Foo` doesn't implement `std::fmt::Display``, `ERROR `Bar` doesn't implement `std::fmt::Display``.
