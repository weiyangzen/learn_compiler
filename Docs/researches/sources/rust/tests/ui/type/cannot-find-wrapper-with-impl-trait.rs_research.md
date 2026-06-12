# Research: sources/rust/tests/ui/type/cannot-find-wrapper-with-impl-trait.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are `impl Trait` lowering. Top-level comments frame the case as: `! Regression test for issue <https://github.com/rust-lang/rust/issues/53300>`; `! Tests that an undefined type (Wrapper) used with impl Trait correctly gives E0412.`.

## Important APIs/Data Structures
- Important declarations include `trait A` at line 4; `fn add` at line 5; `fn addition` at line 8; `fn main` at line 11.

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
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 9 (`cannot find type `Wrapper` in this scope [E0425]`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
