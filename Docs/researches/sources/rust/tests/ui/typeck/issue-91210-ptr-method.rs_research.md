# Research: sources/rust/tests/ui/typeck/issue-91210-ptr-method.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are diagnostic suggestions. It is tied to regression issue(s) #91210. Top-level comments frame the case as: `Regression test for issue #91210.`.

## Important APIs/Data Structures
- Important declarations include `struct Foo` at line 7; `fn blah` at line 9; `fn main` at line 15.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ run-rustfix`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ run-rustfix`.
- Inline diagnostic signal: error=1, help=1.
- Representative annotations: error at line 11 (` attempted to take value of method`); help at line 12 (` to access the field, dereference first`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
