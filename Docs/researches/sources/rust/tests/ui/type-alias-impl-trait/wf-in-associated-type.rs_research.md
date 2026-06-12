# Research: sources/rust/tests/ui/type-alias-impl-trait/wf-in-associated-type.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, associated types, well-formedness. Top-level comments frame the case as: `WF check for impl Trait in associated type position.`; `The hidden type here (&'a T) requires proving T: 'a.`; `We know it holds because of implied bounds from the impl header.`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 15; `type Opaque1` at line 16; `fn constrain_opaque1` at line 17; `impl` at line 20; `type Opaque1` at line 21; `fn constrain_opaque1` at line 22; `trait Trait` at line 32; `type Opaque` at line 33; `fn constrain_opaque` at line 34; `impl` at line 37; `type Opaque` at line 38; `fn constrain_opaque` at line 39; `fn main` at line 47.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@ revisions: pass pass_next fail`, `@ [pass] check-pass`, `@ [pass_next] compile-flags: -Znext-solver`, `@ [pass_next] check-pass`, `@ [fail] check-fail`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: pass pass_next fail`; `@ [pass] check-pass`; `@ [pass_next] compile-flags: -Znext-solver`; `@ [pass_next] check-pass`; `@ [fail] check-fail`.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 41 (`the parameter type `T` may not live long enough`); error at line 42 (`the parameter type `T` may not live long enough`).
- The file is expected to type-check without producing the annotated failure output.
