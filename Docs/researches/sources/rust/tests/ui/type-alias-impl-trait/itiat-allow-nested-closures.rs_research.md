# Research: sources/rust/tests/ui/type-alias-impl-trait/itiat-allow-nested-closures.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, associated types.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 6; `type Assoc` at line 7; `fn bar` at line 8; `impl Foo` at line 11; `type Assoc` at line 12; `fn bar` at line 13; `fn main` at line 26.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@ revisions: ok bad`, `@ [ok] check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ revisions: ok bad`; `@ [ok] check-pass`.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 21 (`mismatched types`); error at line 22 (`mismatched types`).
- The file is expected to type-check without producing the annotated failure output.
