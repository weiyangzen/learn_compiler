# Research: sources/rust/tests/ui/type/type-check/issue-67273-assignment-match-prior-arm-bool-expected-unit.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are inference, diagnostic suggestions. It is tied to regression issue(s) #67273. Top-level comments frame the case as: `Expected type is an inference variable ?T`; `because the match is used as a statement.`; `This is the "initial" type of the coercion.`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 1.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. `match` expressions are part of the control flow and exercise arm unification or pattern typing. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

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
- Representative annotations: error at line 23 (``match` arms have incompatible types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
