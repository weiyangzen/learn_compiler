# Research: sources/rust/tests/ui/object-lifetime/object-lifetime-default-default-to-static.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that `Box<Test>` is equivalent to `Box<Test+'static>`, both in fields and fn arguments.

## Important APIs/Data Structures
- Functions: `foo`, `a`, `b`, `c`, `d`, `main`.
- Structs: `SomeStruct`.
- Traits: `Test`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
