# Research: sources/rust/tests/ui/type-alias-impl-trait/wf-check-rpit-lifetimes.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, well-formedness.

## Important APIs/Data Structures
- Important declarations include `struct Key` at line 3; `struct Value` at line 5; `struct DiagnosticBuilder` at line 9; `impl` at line 13; `fn iter` at line 14; `fn main` at line 19.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
imports `std::collections::HashMap`; UI-test directives `@check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
