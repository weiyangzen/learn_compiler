# Research: sources/rust/tests/ui/type-alias-impl-trait/imply_bounds_from_bounds_param.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints, associated types, borrowing or adjustment behavior.

## Important APIs/Data Structures
- Important declarations include `trait Callable` at line 6; `type Output` at line 7; `fn call` at line 8; `trait PlusOne` at line 11; `fn plus_one` at line 12; `impl` at line 15; `fn plus_one` at line 16; `impl` at line 21; `type Output` at line 22; `fn call` at line 23; `fn test` at line 28; `fn main` at line 33.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@revisions: edition2015 edition2024`, `@[edition2015] edition:2015`, `@[edition2024] edition:2024`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@revisions: edition2015 edition2024`; `@[edition2015] edition:2015`; `@[edition2024] edition:2024`.
- Inline diagnostic signal: error=5.
- Representative annotations: error at line 30 (`hidden type for `impl PlusOne` captures lifetime that does not appear in bounds`); error at line 36 (`cannot borrow `z` as mutable more than once`); error at line 38 (`cannot borrow `z` as immutable`); error at line 40 (`cannot borrow `z` as immutable`); error at line 42 (`cannot borrow `z` as immutable`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
