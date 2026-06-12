# Research: sources/rust/tests/ui/typeck/cyclic_type_ice.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are closure typing, coroutine lowering.

## Important APIs/Data Structures
- Important declarations include `fn thing` at line 1; `fn main` at line 7.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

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
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 3 (` closure/coroutine type that references itself`); error at line 4 (` this function takes 2 arguments but 1 argument was supplied`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
