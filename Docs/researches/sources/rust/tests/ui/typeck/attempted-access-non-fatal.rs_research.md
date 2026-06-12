# Research: sources/rust/tests/ui/typeck/attempted-access-non-fatal.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. Top-level comments frame the case as: `Check that bogus field access is non-fatal`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 2.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=6.
- Representative annotations: error at line 4 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`); error at line 5 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`); error at line 6 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`); error at line 7 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`); error at line 8 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`); error at line 9 (``{integer}` is a primitive type and therefore doesn't have fields [E0610]`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
