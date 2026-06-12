# Research: sources/rust/tests/ui/typeck/non-function-call-error.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. It is tied to regression issue(s) #10969, #22468. Top-level comments frame the case as: `! Regression test for issue #10969, #22468`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 3; `fn foo` at line 13; `fn func` at line 17.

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
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 6 (` expected function, found `&str``); error at line 10 (`expected function, found `i32``); error at line 18 (`expected function, found `i32``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
