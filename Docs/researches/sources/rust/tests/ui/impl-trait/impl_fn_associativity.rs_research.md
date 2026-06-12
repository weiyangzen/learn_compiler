# Research: sources/rust/tests/ui/impl-trait/impl_fn_associativity.rs

## Purpose
Check that `ff_debug` is `() -> (() -> Debug)` and not `(() -> ()) -> Debug`. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `f_debug`, `ff_debug`, `multi`, `main`, `assert_send`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `8` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `2` assertion macro call(s), and `3` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_fn_trait_return)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `format!`.
- Runtime assertions or const-evaluable assertions provide `2` direct behavioral check(s).

## Dependencies
- notable `use` paths include `std::fmt::Debug`
- unstable feature gates: `impl_trait_in_fn_trait_return`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `26` line(s), `5` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
