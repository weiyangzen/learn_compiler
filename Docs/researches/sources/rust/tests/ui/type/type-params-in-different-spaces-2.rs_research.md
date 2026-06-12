# Research: sources/rust/tests/ui/type/type-params-in-different-spaces-2.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. Top-level comments frame the case as: `Test static calls to make sure that we align the Self and input`; `type parameters on a trait correctly.`.

## Important APIs/Data Structures
- Important declarations include `trait Tr` at line 4; `fn op` at line 5; `trait A` at line 8; `fn test` at line 9; `trait B` at line 14; `fn test` at line 15; `fn main` at line 20.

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
- Representative annotations: error at line 10 (`E0277`); error at line 16 (`E0277`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
