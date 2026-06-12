# Research: sources/rust/tests/ui/impl-trait/generic-with-implicit-hrtb-without-dyn.rs

## Purpose
[pre2021]~^ ERROR: the trait bound `(): AsRef<(dyn for<'a> Fn(&'a ()) + 'static)>` is not satisfied [E0277] [edition2021]~^^ ERROR: expected a type, found a trait [E0782] [edition2021]~| ERROR: expected a type, found a trait [E0782]. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `compiletest UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `ice`, `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `1` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(warnings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: pre2021 edition2021`, `//@[pre2021] edition:2015..2021`, `//@[edition2021] edition:2021`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `14` line(s), `2` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
