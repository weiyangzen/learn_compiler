# Research: sources/rust/tests/ui/typeck/ice-self-mismatch-const-generics.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are const generics or const contexts, type mismatch reporting. Top-level comments frame the case as: `Checks that the following does not ICE when constructing type mismatch diagnostic involving`; `Self and const generics.`; `Issue: <https://github.com/rust-lang/rust/issues/122467>`.

## Important APIs/Data Structures
- Important declarations include `struct GenericStruct` at line 5; `impl` at line 9; `fn new` at line 10; `struct GenericStruct2` at line 16; `impl` at line 18; `fn new` at line 19; `fn main` at line 25.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 12 (`mismatched types`); error at line 21 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
