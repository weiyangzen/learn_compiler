# Research: sources/rust/tests/ui/type-alias-impl-trait/struct-assignment-validity.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are `impl Trait` lowering, associated types. Top-level comments frame the case as: `Check that we don't cause cycle errors when validating pre-RevealOpaques MIR`; `that assigns opaques through normalized projections.`.

## Important APIs/Data Structures
- Important declarations include `struct Bar` at line 9; `trait Trait` at line 11; `type Assoc` at line 12; `fn foo` at line 13; `impl Trait` at line 16; `type Assoc` at line 17; `fn foo` at line 18; `struct Foo` at line 27; `fn main` at line 31.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@ compile-flags: -Zvalidate-mir`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ compile-flags: -Zvalidate-mir`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
