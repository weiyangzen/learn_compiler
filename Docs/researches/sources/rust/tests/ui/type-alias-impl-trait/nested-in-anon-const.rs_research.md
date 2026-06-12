# Research: sources/rust/tests/ui/type-alias-impl-trait/nested-in-anon-const.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, unconstrained generics, const generics or const contexts. It is tied to regression issue(s) #119295. Top-level comments frame the case as: `Regression test for issue #119295.`.

## Important APIs/Data Structures
- Important declarations include `type Bar` at line 5; `type S` at line 6; `fn lint_me` at line 9; `type B` at line 13; `fn main` at line 21.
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
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 12 (`mismatched types`); error at line 14 (`unconstrained opaque type`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
