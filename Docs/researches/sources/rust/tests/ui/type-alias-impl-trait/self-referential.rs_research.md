# Research: sources/rust/tests/ui/type-alias-impl-trait/self-referential.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization.

## Important APIs/Data Structures
- Important declarations include `type Bar` at line 3; `fn bar` at line 6; `type Foo` at line 11; `fn foo` at line 14; `type Moo` at line 19; `fn moo` at line 22; `fn main` at line 27.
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
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 7 (`can't compare `&i32` with `Bar<'b, 'a>``); error at line 15 (`can't compare `&i32` with `(i32, Foo<'a, 'b>::{opaque#0}<'a, 'b>)``); error at line 23 (`can't compare `&i32` with `(i32, Moo<'b, 'a>::{opaque#0}<'b, 'a>)``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
