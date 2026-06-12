# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-69136-inner-lifetime-resolve-error.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints, associated types. It is tied to regression issue(s) #69136. Top-level comments frame the case as: `! Regression test for #69136`; `! This test checks that the unknown lifetime 'a doesn't cause`; `! ICEs after emitting the error.`.

## Important APIs/Data Structures
- Important declarations include `trait SomeTrait` at line 7; `impl SomeTrait` at line 9; `trait WithAssoc` at line 11; `type AssocType` at line 12; `impl` at line 15; `type AssocType` at line 16; `type Return` at line 19; `fn my_fun` at line 23; `fn main` at line 25.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`.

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
- Representative annotations: error at line 20 (`use of undeclared lifetime name `'a``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
