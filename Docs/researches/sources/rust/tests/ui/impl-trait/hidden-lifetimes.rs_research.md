# Research: sources/rust/tests/ui/impl-trait/hidden-lifetimes.rs

## Purpose
Test to show what happens if we were not careful and allowed invariant lifetimes to escape though an impl trait. Specifically we swap a long lived and short lived reference, giving us a dangling pointer. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Swap`; functions `swap`, `hide_ref`, `dangle_ref`, `hide_rc_refcell`, `dangle_rc_refcell`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- notable `use` paths include `std::cell::RefCell`, `std::rc::Rc`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: edition2015 edition2024 polonius_alpha`, `//@ ignore-compare-mode-polonius (explicit revisions)`, `//@ [edition2015] edition: 2015`, `//@ [edition2024] edition: 2024`, `//@ [polonius_alpha] known-bug: #153215`, `//@ [polonius_alpha] check-pass`, `//@ [polonius_alpha] edition: 2024`, `//@ [polonius_alpha] compile-flags: -Zpolonius=next`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `72` line(s), `6` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
