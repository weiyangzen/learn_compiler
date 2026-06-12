# Research: sources/rust/tests/ui/type-alias-impl-trait/underconstrained_lifetime.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints. Top-level comments frame the case as: `Even _defining_use with an explicit 'a: 'b compiles fine, too.`.

## Important APIs/Data Structures
- Important declarations include `trait ProofForConversion` at line 5; `fn convert` at line 6; `impl` at line 9; `fn convert` at line 10; `type Converter` at line 15; `fn _defining_use` at line 19; `fn extend_lifetime` at line 24; `fn main` at line 28.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::marker::PhantomData`; feature gates `type_alias_impl_trait`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 21 (`reference has a longer lifetime than the data it references`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
