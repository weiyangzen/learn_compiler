# Research: sources/rust/tests/ui/type-alias-impl-trait/impl_trait_for_same_tait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization. Top-level comments frame the case as: `If the hidden type is the same, this is effectively a second impl for the same type.`; `Even completely different opaque types must conflict.`; `And obviously the hidden type must conflict, too.`.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 3; `impl Foo` at line 4; `impl Foo` at line 5; `type Bar` at line 7; `fn defining_use` at line 9; `trait Bop` at line 13; `impl Bop` at line 15; `impl Bop` at line 18; `type Barr` at line 21; `fn defining_use2` at line 23; `impl Bop` at line 28; `impl Bop` at line 32; `fn main` at line 35.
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
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 19 (`conflicting implementations`); error at line 29 (`conflicting implementations`); error at line 33 (`conflicting implementations`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
