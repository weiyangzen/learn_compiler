# Research: sources/rust/tests/ui/type-alias-impl-trait/impl_trait_in_trait_defined_outside_trait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are `impl Trait` lowering, associated types, const generics or const contexts. Top-level comments frame the case as: `! Check that we cannot instantiate a hidden type in the body`; `! of an assoc fn or const unless mentioned in the signature.`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 6; `type Assoc` at line 7; `fn foo` at line 8; `fn bar` at line 9; `impl Trait` at line 12; `type Assoc` at line 13; `fn foo` at line 14; `fn bar` at line 17; `trait Trait2` at line 22; `type Assoc` at line 23; `const FOO` at line 24; `fn bar` at line 25; `impl Trait2` at line 28; `type Assoc` at line 29; 3 additional item declarations.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 15 (` mismatched types`); error at line 31 (` mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
