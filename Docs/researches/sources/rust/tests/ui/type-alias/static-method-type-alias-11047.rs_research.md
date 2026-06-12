# Research: sources/rust/tests/ui/type-alias/static-method-type-alias-11047.rs

## Purpose
This Rust UI test covers type alias checking and diagnostics. Top-level comments frame the case as: `! Regression test for https://github.com/rust-lang/rust/issues/11047`; `Test that static methods can be invoked on type aliases`.

## Important APIs/Data Structures
- Important declarations include `struct Qux` at line 11; `impl Qux` at line 13; `fn new` at line 14; `fn main` at line 20; `type Ham` at line 22; `type StringVec` at line 26.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
UI-test directives `@ run-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ run-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to compile and run successfully under compiletest.
