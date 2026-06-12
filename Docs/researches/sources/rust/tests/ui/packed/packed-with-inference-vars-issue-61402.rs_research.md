# Research: sources/rust/tests/ui/packed/packed-with-inference-vars-issue-61402.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: If a struct is packed and its last field has drop glue, then that field needs to be Sized (to allow it to be destroyed out-of-place). This is checked by the compiler during wfcheck. That check used

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `S`, `PackedAssocSized`.
- Traits: `Trait`.
- Impl blocks under test: `impl Trait<X> for S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points


## Risks
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
