# Research: sources/rust/tests/ui/type-alias-impl-trait/recursive-tait-conflicting-defn.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, recursive types. Top-level comments frame the case as: `issue: 113596`.

## Important APIs/Data Structures
- Important declarations include `trait Test` at line 5; `struct A` at line 7; `impl Test` at line 9; `struct B` at line 11; `impl` at line 15; `type TestImpl` at line 17; `fn test` at line 20; `fn make_option2` at line 25; `fn make_option` at line 31; `fn main` at line 35.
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
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 26 (`cannot resolve opaque type`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
