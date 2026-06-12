# Research: sources/rust/tests/ui/impl-trait/equality-rpass.rs

## Purpose
This file is a run-pass Rust UI test for `impl Trait` behavior. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`, `Leak`, `CheckIfSend`; type aliases `T`; functions `hide`, `leak`, `check`, `lucky_seven`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `5` assertion macro call(s), and `1` closure literal(s).
- Crate/item attributes steer the test through `#![feature(specialization)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Runtime assertions or const-evaluable assertions provide `5` direct behavioral check(s).

## Dependencies
- unstable feature gates: `specialization`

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
- Local metrics: `48` line(s), `5` function(s), `3` trait(s), `0` impl block(s), and `0` macro definition(s).
