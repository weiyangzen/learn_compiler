# Research: sources/rust/tests/ui/typeck/issue-52082-type-param-shadows-existing-type.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #52082. Top-level comments frame the case as: `Fix issue 52082: Confusing error if accidentally defining a type parameter with the same name as`; `an existing type`; `To this end, make sure that when trying to retrieve a field of a (reference to) type parameter,`.

## Important APIs/Data Structures
- Important declarations include `struct Point` at line 7; `impl Point` at line 13; `fn add` at line 15; `trait Eq` at line 21; `fn equals_ref` at line 23; `fn equals_val` at line 24; `impl Eq` at line 27; `fn equals_ref` at line 29; `fn equals_val` at line 37; `fn main` at line 46.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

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
- Inline diagnostic signal: error=8.
- Representative annotations: error at line 31 (`no field `x` on type `&Point` [E0609]`); error at line 32 (`no field `x` on type `&Point` [E0609]`); error at line 33 (`no field `y` on type `&Point` [E0609]`); error at line 34 (`no field `y` on type `&Point` [E0609]`); error at line 39 (`no field `x` on type `Point` [E0609]`); error at line 40 (`no field `x` on type `Point` [E0609]`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
