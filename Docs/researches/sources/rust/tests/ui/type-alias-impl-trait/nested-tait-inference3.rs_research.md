# Research: sources/rust/tests/ui/type-alias-impl-trait/nested-tait-inference3.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior.

## Important APIs/Data Structures
- Important declarations include `type FooX` at line 6; `trait Foo` at line 8; `impl Foo` at line 10; `fn foo` at line 13; `fn main` at line 18.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::fmt::Debug`; feature gates `type_alias_impl_trait`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 14 (` item does not constrain`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
