# Research: sources/rust/tests/ui/type/type-ascription.rs

## Purpose
This Rust UI test covers type ascription parsing or diagnostics. The local stress points are const generics or const contexts. Top-level comments frame the case as: `Type ascription doesn't lead to unsoundness`.

## Important APIs/Data Structures
- Important declarations include `const C1` at line 10; `const C2` at line 11; `struct S` at line 13; `fn main` at line 17.
- Enabled unstable features include `type_ascription`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::mem`; feature gates `type_ascription`; UI-test directives `@ run-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ run-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to compile and run successfully under compiletest.
