# Research: sources/rust/tests/ui/type-alias-impl-trait/in-assoc-ty-early-bound2.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints, closure typing, associated types.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 3; `type Assoc` at line 4; `fn bar` at line 5; `impl Foo` at line 8; `type Assoc` at line 9; `fn bar` at line 10; `fn main` at line 21.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 16 (`expected generic lifetime parameter, found `'_``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
