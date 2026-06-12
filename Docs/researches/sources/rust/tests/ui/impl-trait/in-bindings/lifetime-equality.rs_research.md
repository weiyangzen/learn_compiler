# Research: sources/rust/tests/ui/impl-trait/in-bindings/lifetime-equality.rs

## Purpose
A test for #61773 which would have been difficult to support if we were to represent `impl_trait_in_bindings` using opaque types. It belongs to the ``impl Trait` in associated type bindings` cluster and exercises opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; functions `bar`, `force_equal`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_bindings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- unstable feature gates: `impl_trait_in_bindings`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics.

## Risks
- Compiler changes around opaque types nested in binding syntax, lifetime capture, nesting, and trait failure diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `19` line(s), `3` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
