# Research: sources/rust/tests/ui/type-alias-impl-trait/impl-trait-in-type-alias-with-bad-substs.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, unconstrained generics, associated types, borrowing or adjustment behavior. Top-level comments frame the case as: `We weren't checking that the trait and impl generics line up in the`; `normalization-shortcut code in OpaqueTypeCollector.`.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 8; `type Bar` at line 9; `type Baz` at line 11; `fn test` at line 13; `impl Foo` at line 16; `type Bar` at line 17; `type Baz` at line 19; `fn test` at line 23; `fn main` at line 28.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::ops::Deref`; feature gates `impl_trait_in_assoc_type`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 20 (`type `Baz` has 1 type parameter but its trait declaration has 0 type parameters`); error at line 21 (` unconstrained opaque type`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
