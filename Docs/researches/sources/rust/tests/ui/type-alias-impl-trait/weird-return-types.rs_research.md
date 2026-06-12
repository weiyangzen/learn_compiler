# Research: sources/rust/tests/ui/type-alias-impl-trait/weird-return-types.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are async lowering.

## Important APIs/Data Structures
- Important declarations include `type Foo` at line 10; `fn f` at line 13; `fn main` at line 17.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::fmt::Debug`, `std::future::Future`; feature gates `type_alias_impl_trait`; UI-test directives `@ edition:2018`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ edition:2018`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
