# Research: sources/rust/tests/ui/type-alias-impl-trait/wf-nested.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, associated types, well-formedness. Top-level comments frame the case as: `Well-formedness of nested opaque types, i.e. impl Sized in`; `type Outer = impl Trait<Assoc = impl Sized>. We check that`; `the nested type is well-formed, even though this would also`.

## Important APIs/Data Structures
- Important declarations include `struct IsStatic` at line 8; `trait Trait` at line 10; `type Out` at line 11; `fn get` at line 13; `impl` at line 18; `type Out` at line 19; `type OuterOpaque1` at line 28; `fn define` at line 30; `fn define_rpit` at line 33; `type InnerOpaque` at line 39; `type OuterOpaque2` at line 40; `fn define_nested_rpit` at line 42; `fn main` at line 45.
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
- Representative annotations: error at line 31 (``T` may not live long enough`); error at line 34 (`the parameter type `T` may not live long enough`); error at line 43 (`the parameter type `T` may not live long enough`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
