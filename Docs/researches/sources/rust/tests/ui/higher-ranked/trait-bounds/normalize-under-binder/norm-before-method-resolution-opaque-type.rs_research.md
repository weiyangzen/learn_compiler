# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/normalize-under-binder/norm-before-method-resolution-opaque-type.rs

## Purpose
In the next solver, the opaque was previously defined by using the where-bound when checking whether the alias is `Sized`, constraining the opaque. Instead, the alias-bound is now used, which means the opaque is never constrained. It belongs to the `normalization under higher-ranked binders` cluster and exercises projection normalization, alias expansion, and method resolution while binders are still in scope. The compiletest mode is `compiletest UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; type aliases `Out`, `Foo`; functions `weird_bound`, `main`.
- Language constructs counted in the file include `2` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Foo)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- unstable feature gates: `type_alias_impl_trait`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with projection normalization, alias expansion, and method resolution while binders are still in scope.

## Risks
- Compiler changes around projection normalization, alias expansion, and method resolution while binders are still in scope can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: old next`, `//@[next] compile-flags: -Znext-solver`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `32` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
