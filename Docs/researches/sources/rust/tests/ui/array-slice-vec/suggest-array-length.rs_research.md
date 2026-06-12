# Research: sources/rust/tests/ui/array-slice-vec/suggest-array-length.rs

## Purpose
This UI test fixture exercises array, slice, vector, indexing, pattern, and const-length semantics in `suggest-array-length.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `Foo`, `REF_FOO`, `Statik`, `variables`, `REF_STATIK`. Array/slice/vector constructs are central: fixed arrays, slices, `Vec`, indexing, repeat syntax, raw slice pointers, or slice patterns depending on the fixture.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![allow(unused_variables, dead_code, non_upper_case_globals)]`

## Integration Points
It integrates with the Rust UI `array-slice-vec` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; array and slice behavior can shift with const-eval, borrow checking, pattern exhaustiveness, and MIR optimizations.

## Test/Build Signals
Compiletest directives: run-rustfix. Inline diagnostic markers: ERROR=4. The expected build signal is matching compiler diagnostics.
