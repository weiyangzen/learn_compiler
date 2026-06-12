# Research: sources/rust/tests/ui/array-slice-vec/new-style-fixed-length-vec.rs

## Purpose
This UI test fixture exercises array, slice, vector, indexing, pattern, and const-length semantics in `new-style-fixed-length-vec.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `main`, `FOO`. Array/slice/vector constructs are central: fixed arrays, slices, `Vec`, indexing, repeat syntax, raw slice pointers, or slice patterns depending on the fixture.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
No explicit external crates, feature gates, imports, target restrictions, or compile flags were detected beyond Rust UI harness defaults.

## Integration Points
It integrates with the Rust UI `array-slice-vec` suite through compiletest directives and `//~` annotations.

## Risks
array and slice behavior can shift with const-eval, borrow checking, pattern exhaustiveness, and MIR optimizations.

## Test/Build Signals
Compiletest directives: run-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is compile plus successful execution.
