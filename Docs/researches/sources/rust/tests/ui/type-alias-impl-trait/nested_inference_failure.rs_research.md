# Research: sources/rust/tests/ui/type-alias-impl-trait/nested_inference_failure.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, inference. Top-level comments frame the case as: `! This test checks that we can successfully infer`; `! the hidden type of FooImpl to be Foo<i32, {closure}>`; `! and ImplT to be i32. This test used to fail, because`.

## Important APIs/Data Structures
- Important declarations include `struct Foo` at line 17; `type ImplT` at line 22; `type FooImpl` at line 23; `fn bar` at line 26; `fn main` at line 30.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
imports `std::fmt::Debug`, `std::marker::PhantomData`; feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`, `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`; `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
