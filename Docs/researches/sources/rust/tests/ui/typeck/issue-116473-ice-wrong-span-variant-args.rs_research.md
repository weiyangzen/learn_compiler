# Research: sources/rust/tests/ui/typeck/issue-116473-ice-wrong-span-variant-args.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are recursive types, occurs-check. It is tied to regression issue(s) #116473. Top-level comments frame the case as: `Regression test for ICE #116473.`; `The ICE occurs when arguments are specified on an enum variant`; `(which is illegal) and the variant and its preceding path are`.

## Important APIs/Data Structures
- Important declarations include `enum Enum` at line 8; `type EnumUnit` at line 10; `fn main` at line 83.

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
- Inline diagnostic signal: error=14.
- Representative annotations: error at line 16 (`type arguments are not allowed on this type`); error at line 17 (`mismatched types`); error at line 26 (`type arguments are not allowed on this type`); error at line 27 (`mismatched types`); error at line 39 (`type arguments are not allowed on this type`); error at line 40 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
