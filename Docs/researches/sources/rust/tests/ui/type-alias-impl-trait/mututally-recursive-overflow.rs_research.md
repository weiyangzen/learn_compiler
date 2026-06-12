# Research: sources/rust/tests/ui/type-alias-impl-trait/mututally-recursive-overflow.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are recursive types, associated types.

## Important APIs/Data Structures
- Important declarations include `trait A` at line 9; `type Assoc` at line 10; `fn test` at line 12; `trait B` at line 16; `type Assoc` at line 17; `fn test` at line 19; `impl` at line 22; `type Assoc` at line 23; `fn test` at line 25; `fn main` at line 30; `impl` at line 34; `type Assoc` at line 35; `fn test` at line 37.
- Enabled unstable features include `rustc_attrs`, `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `rustc_attrs`, `impl_trait_in_assoc_type`; UI-test directives `@ edition: 2021`, `@ build-fail`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ edition: 2021`; `@ build-fail`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 3 (`overflow evaluating the requirement `<() as B>::Assoc == _``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
