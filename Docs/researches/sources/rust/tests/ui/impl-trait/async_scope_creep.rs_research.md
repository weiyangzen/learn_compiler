# Research: sources/rust/tests/ui/impl-trait/async_scope_creep.rs

## Purpose
This file is a check-pass Rust UI test for `impl Trait` behavior. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `AsyncRead`; structs `Pending`, `CantOpen`; type aliases `PendingReader`, `OpeningReadFuture`; functions `read`, `read_fut`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `6` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(type_alias_impl_trait)]`, `#[cfg(tait)]`, `#[cfg(tait)]`, `#[define_opaque(OpeningReadFuture)]`, `#[cfg(rpit)]`, `#[define_opaque(PendingReader)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- unstable feature gates: `type_alias_impl_trait`
- edition directive: `2021`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Conditional compilation means some checks only execute on targets with the requested capabilities.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ edition:2021`, `//@ check-pass`, `//@ revisions: tait rpit`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `39` line(s), `3` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
