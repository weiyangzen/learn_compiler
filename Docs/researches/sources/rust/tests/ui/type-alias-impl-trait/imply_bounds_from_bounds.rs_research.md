# Research: sources/rust/tests/ui/type-alias-impl-trait/imply_bounds_from_bounds.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are associated types.

## Important APIs/Data Structures
- Important declarations include `trait Callable` at line 5; `type Output` at line 6; `fn call` at line 7; `type OutputHelper` at line 10; `impl` at line 11; `type Output` at line 12; `fn call` at line 14; `fn test` at line 17; `fn want_static` at line 21; `fn test2` at line 23; `fn main` at line 27.
- Enabled unstable features include `impl_trait_in_assoc_type`, `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `impl_trait_in_assoc_type`, `type_alias_impl_trait`; UI-test directives `@ check-pass`.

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
