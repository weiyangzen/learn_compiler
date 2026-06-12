# Research: sources/rust/tests/ui/type/type-recursive.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are recursive types.

## Important APIs/Data Structures
- Important declarations include `struct T1` at line 1; `struct T2` at line 6; `type OptionT3` at line 10; `struct T3` at line 12; `struct T4` at line 16; `enum T5` at line 18; `enum T6` at line 22; `struct T7` at line 26; `fn main` at line 30.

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
- Inline diagnostic signal: error=7.
- Representative annotations: error at line 1 (`E0072`); error at line 6 (`E0072`); error at line 12 (`E0072`); error at line 16 (`E0072`); error at line 18 (`E0072`); error at line 22 (`E0072`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
