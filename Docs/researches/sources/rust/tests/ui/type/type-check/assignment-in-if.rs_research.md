# Research: sources/rust/tests/ui/type/type-check/assignment-in-if.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. Top-level comments frame the case as: `Test that the parser does not attempt to parse struct literals`; `within assignments in if expressions.`; `x { ... } should not be interpreted as a struct literal here`.

## Important APIs/Data Structures
- Important declarations include `struct Foo` at line 6; `fn main` at line 10.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Conditional expressions contribute branch coercion or expected-type propagation. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=13.
- Representative annotations: error at line 16 (`mismatched types`); error at line 21 (`mismatched types`); error at line 26 (`mismatched types`); error at line 31 (`mismatched types`); error at line 36 (`mismatched types`); error at line 38 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
