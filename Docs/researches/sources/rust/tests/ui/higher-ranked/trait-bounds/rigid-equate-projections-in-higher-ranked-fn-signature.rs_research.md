# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/rigid-equate-projections-in-higher-ranked-fn-signature.rs

## Purpose
/ This triggers an ICE with (and without) `--emit metadata` using the old / trait solver: / ``` / rustc +nightly-2023-01-09 \ / tests/ui/higher-ranked/trait-bounds/rigid-equate-projections-in-higher-ranked-fn-signature.rs / ```. It belongs to the `higher-ranked trait bounds` cluster and exercises HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; type aliases `Assoc`; functions `foo`, `bar`, `main`.
- Language constructs counted in the file include `4` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior.

## Risks
- Compiler changes around HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: current next`, `//@[current] check-pass`, `//@[next] compile-flags: -Znext-solver`, `//@[next] check-fail`, `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `30` line(s), `3` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
