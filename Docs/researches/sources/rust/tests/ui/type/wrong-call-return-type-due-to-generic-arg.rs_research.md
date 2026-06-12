# Research: sources/rust/tests/ui/type/wrong-call-return-type-due-to-generic-arg.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. Top-level comments frame the case as: `Should not trigger.`; `Should trigger exactly once for the first argument.`; `Should trigger.`.

## Important APIs/Data Structures
- Important declarations include `fn function` at line 1; `struct S` at line 5; `impl S` at line 6; `fn method` at line 7; `fn wrong_arg_type` at line 12; `fn main` at line 16.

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
- Inline diagnostic signal: error=6.
- Representative annotations: error at line 18 (`mismatched types`); error at line 19 (`mismatched types`); error at line 22 (`arguments to this function are incorrect`); error at line 25 (`mismatched types`); error at line 26 (`mismatched types`); error at line 27 (`arguments to this function are incorrect`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
