# Research: sources/rust/tests/ui/type-alias-impl-trait/variance.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, lifetime and outlives constraints, unconstrained generics.

## Important APIs/Data Structures
- Important declarations include `trait Captures` at line 5; `impl` at line 6; `type NotCapturedEarly` at line 8; `type CapturedEarly` at line 11; `type NotCapturedLate` at line 14; `type Captured` at line 18; `type Bar` at line 22; `trait Foo` at line 25; `type ImplicitCapture` at line 26; `type ExplicitCaptureFromHeader` at line 28; `type ExplicitCaptureFromGat` at line 30; `impl` at line 33; `type ImplicitCapture` at line 34; `type ExplicitCaptureFromHeader` at line 37; 13 additional item declarations.
- Enabled unstable features include `rustc_attrs`, `type_alias_impl_trait`, `impl_trait_in_assoc_type`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `rustc_attrs`, `type_alias_impl_trait`, `impl_trait_in_assoc_type`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=29.
- Representative annotations: error at line 8 (`['a: *, 'a: o]`); error at line 9 (` unconstrained opaque type`); error at line 11 (`['a: *, 'a: o]`); error at line 12 (` unconstrained opaque type`); error at line 14 (`['a: *, 'a: o, 'b: o]`); error at line 15 (``impl Trait` cannot capture higher-ranked lifetime from `dyn` type`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
