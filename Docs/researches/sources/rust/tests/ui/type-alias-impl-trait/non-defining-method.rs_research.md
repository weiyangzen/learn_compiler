# Research: sources/rust/tests/ui/type-alias-impl-trait/non-defining-method.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, associated types, type mismatch reporting. Top-level comments frame the case as: `! This test checks that we don't follow up`; `! with type mismatch errors of opaque types`; `! with their hidden types if we failed the`.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 8; `type Bar` at line 9; `fn foo` at line 10; `fn bar` at line 11; `impl Foo` at line 14; `type Bar` at line 15; `fn foo` at line 16; `fn bar` at line 19; `fn main` at line 22.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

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
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 17 (`non-defining opaque type use`); error at line 18 (`expected generic type parameter, found `u32``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
