# Research: sources/rust/tests/ui/typeck/issue-90483-inaccessible-field-adjustment.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are closure typing. It is tied to regression issue(s) #90483.

## Important APIs/Data Structures
- Important declarations include `struct S` at line 4; `impl S` at line 5; `fn foo` at line 6; `fn bar` at line 10; `fn main` at line 14.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ edition:2021`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ edition:2021`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 11 (`E0616`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
