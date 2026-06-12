# Research: sources/rust/tests/ui/typeck/ice-with-expr-not-struct-127332.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are closure typing. It is tied to regression issue(s) #127332. Top-level comments frame the case as: `Regression test for ICE #127332`; `Tests that we do not ICE when a with expr is`; `not a struct but something else like an enum`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 6; `enum Foo` at line 8.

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
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 13 (`functional record update syntax requires a struct`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
