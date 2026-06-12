# Research: sources/rust/tests/ui/typeck/issue-104513-ice.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are `impl Trait` lowering. It is tied to regression issue(s) #104513.

## Important APIs/Data Structures
- Important declarations include `struct S` at line 1; `fn f` at line 2; `fn main` at line 6.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 3 (`cannot find trait `Oops` in this scope`); error at line 4 (``impl Trait` is not allowed in the type of variable bindings`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
