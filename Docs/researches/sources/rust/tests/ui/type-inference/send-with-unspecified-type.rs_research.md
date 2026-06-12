# Research: sources/rust/tests/ui/type-inference/send-with-unspecified-type.rs

## Purpose
This Rust UI test covers type inference and fallback behavior. The local stress points are closure typing, inference. Top-level comments frame the case as: `! regression test for <https://github.com/rust-lang/rust/issues/25368>`.

## Important APIs/Data Structures
- Important declarations include `struct Foo` at line 7; `fn main` at line 9.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::sync::mpsc::channel`, `std::thread::spawn`, `std::marker::PhantomData`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 14 (`type annotations needed`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
