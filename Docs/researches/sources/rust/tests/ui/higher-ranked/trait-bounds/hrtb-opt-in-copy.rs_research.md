# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-opt-in-copy.rs

## Purpose
Test that we handle binder levels correctly when checking whether a type can implement `Copy`. In particular, we had a bug where we failed to liberate the late-bound regions from the impl, and thus wound up searching for an impl of `for<'tcx> Foo<&'tcx T>`. The impl that exists however is `impl<T> Copy for Foo<T>` and the current rules did not consider that a match (something I would like to revise in. It belongs to the `higher-ranked trait bounds` cluster and exercises HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `Foo`; enums `TyS`, `Bar`; type aliases `Ty`; functions `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `1` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(dead_code)]`, `#[derive(Copy, Clone)]`, `#[derive(Copy, Clone)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- notable `use` paths include `std::marker::PhantomData`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior.

## Risks
- Compiler changes around HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `28` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
