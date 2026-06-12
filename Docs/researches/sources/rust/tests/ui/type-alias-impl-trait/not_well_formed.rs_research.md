# Research: sources/rust/tests/ui/type-alias-impl-trait/not_well_formed.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are `impl Trait` lowering, associated types. Top-level comments frame the case as: `Can't rustfix because we apply the suggestion twice :^(`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 5; `trait TraitWithAssoc` at line 7; `type Assoc` at line 8; `type Foo` at line 11; `trait Trait` at line 15; `impl` at line 17; `fn foo_desugared` at line 20.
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
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 12 (`associated type `Assoc` not found for `V``); error at line 13 (`associated type `Assoc` not found for `V``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
