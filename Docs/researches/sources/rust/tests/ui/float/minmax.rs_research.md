# Research: sources/rust/tests/ui/float/minmax.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `minmax`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: main; statics: SNAN32, SNAN64

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
imports std::hint::black_box; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/minmax.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ min-llvm-version: 22; //@ run-pass
