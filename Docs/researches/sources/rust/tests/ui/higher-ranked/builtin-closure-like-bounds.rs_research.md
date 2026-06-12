# Research: sources/rust/tests/ui/higher-ranked/builtin-closure-like-bounds.rs

## Purpose
Makes sure that we support closure/coroutine goals where the signature of the item references higher-ranked lifetimes from the *predicate* binder, not its own internal signature binder. This was fixed in <https://github.com/rust-lang/rust/pull/122267>. It belongs to the `higher-ranked lifetime behavior` cluster and exercises late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Dispatch`; structs `Fut`, `Gen`, `Closure`; functions `dispatch`, `main`, `foo`, `uwu`.
- Language constructs counted in the file include `6` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).
- Crate/item attributes steer the test through `#![feature(unboxed_closures, gen_blocks)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- unstable feature gates: `unboxed_closures, gen_blocks`
- edition directive: `2024`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations.

## Risks
- Compiler changes around late-bound lifetimes, `for<'a>` binders, function pointer coercions, and trait solver obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ edition:2024`, `//@ revisions: current next`, `//@[next] compile-flags: -Znext-solver`, `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `57` line(s), `4` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
