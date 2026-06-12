# Research: sources/rust/tests/ui/type-alias-impl-trait/lifetime-def-path-conflict-40731.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, lifetime and outlives constraints, unconstrained generics, associated types. Top-level comments frame the case as: `https://github.com/rust-lang/rust/issues/140731`; `This tests that there's no def path conflict between the`; `remapped lifetime and the lifetime present in the source.`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 7; `impl` at line 9; `type Opq2` at line 10; `fn main` at line 16.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 11 (` unconstrained opaque type`); error at line 12 (` type `Opq2` is not a member of trait `Trait``); error at line 13 (` lifetime name `'a` shadows a lifetime name that is already in scope`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
