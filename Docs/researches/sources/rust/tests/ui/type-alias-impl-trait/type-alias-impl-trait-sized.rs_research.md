# Research: sources/rust/tests/ui/type-alias-impl-trait/type-alias-impl-trait-sized.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior.

## Important APIs/Data Structures
- Important declarations include `type A` at line 5; `fn f1` at line 7; `type B` at line 11; `fn f2` at line 13; `type C` at line 17; `fn f3` at line 19; `type D` at line 23; `fn f4` at line 25; `fn main` at line 29.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
