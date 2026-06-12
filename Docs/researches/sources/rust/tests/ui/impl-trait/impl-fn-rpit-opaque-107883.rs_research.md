# Research: sources/rust/tests/ui/impl-trait/impl-fn-rpit-opaque-107883.rs

## Purpose
Regression test for <https;//github.com/rust-lang/rust/issues/107883>. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `MyFn`; type aliases `Out`; functions `f`, `g`, `h`, `f_`, `f__`, `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `10` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `5` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_fn_trait_return)]`, `#![feature(unboxed_closures)] // only for \`h\``.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- notable `use` paths include `std::fmt::Debug`
- unstable feature gates: `impl_trait_in_fn_trait_return`, `unboxed_closures`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `37` line(s), `6` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
