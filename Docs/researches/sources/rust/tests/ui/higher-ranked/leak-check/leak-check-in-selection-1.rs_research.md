# Research: sources/rust/tests/ui/higher-ranked/leak-check/leak-check-in-selection-1.rs

## Purpose
This file is a run-pass Rust UI test for higher-ranked trait bound leak checking. It belongs to the `higher-ranked trait bound leak checking` cluster and exercises placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; functions `is_higher_ranked`, `main`.
- Language constructs counted in the file include `2` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `1` assertion macro call(s), and `1` closure literal(s).
- Crate/item attributes steer the test through `#![allow(coherence_leak_check)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Runtime assertions or const-evaluable assertions provide `1` direct behavioral check(s).
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations.

## Risks
- Compiler changes around placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`, `//@ revisions: old next`, `//@[next] compile-flags: -Znext-solver`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `24` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
