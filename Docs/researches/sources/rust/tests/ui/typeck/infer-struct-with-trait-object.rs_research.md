# Research: sources/rust/tests/ui/typeck/infer-struct-with-trait-object.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are inference, trait objects. Top-level comments frame the case as: `issue: <https://github.com/rust-lang/rust/issues/11677>`; `Test that type inference works correctly for struct fields containing trait objects.`; `this code used to cause an ICE`.

## Important APIs/Data Structures
- Important declarations include `trait X` at line 11; `fn dummy` at line 12; `struct S` at line 17; `struct F` at line 22; `impl X` at line 23; `fn main` at line 25.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::marker`; UI-test directives `@ run-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ run-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to compile and run successfully under compiletest.
