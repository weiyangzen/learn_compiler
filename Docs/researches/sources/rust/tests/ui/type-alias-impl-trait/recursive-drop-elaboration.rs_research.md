# Research: sources/rust/tests/ui/type-alias-impl-trait/recursive-drop-elaboration.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, recursive types. It is tied to regression issue(s) #122904. Top-level comments frame the case as: `! Regression test for #122904.`.

## Important APIs/Data Structures
- Important declarations include `trait T` at line 5; `type Alias` at line 7; `struct S` at line 9; `impl` at line 10; `fn with_positive` at line 13; `fn main` at line 20.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=3, warn=1.
- Representative annotations: warn at line 14 (` function cannot return without recursing`); error at line 16 (` cannot move out of a shared reference`); error at line 21 (` `main` function has wrong type [E0580]`); error at line 23 (` cannot move out of a shared reference`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
