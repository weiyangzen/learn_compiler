# Research: sources/rust/tests/ui/higher-ranked/subtype/hr-subtype.rs

## Purpose
Targeted tests for the higher-ranked subtyping code. It belongs to the `higher-ranked subtyping` cluster and exercises subtyping, coercion, and placeholder handling for `for<'a>` function and trait types. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `check!`; structs `Inv`, `Co`, `Contra`; functions `gimme`, `subtype`, `supertype`, `main`.
- Language constructs counted in the file include `21` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(dead_code)]`, `#[cfg($rev)]`, `#[cfg($rev)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `check!`.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with subtyping, coercion, and placeholder handling for `for<'a>` function and trait types.

## Risks
- Compiler changes around subtyping, coercion, and placeholder handling for `for<'a>` function and trait types can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Conditional compilation means some checks only execute on targets with the requested capabilities.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: bound_a_vs_bound_a`, `//@ revisions: bound_a_vs_bound_b`, `//@ revisions: bound_inv_a_vs_bound_inv_b`, `//@ revisions: bound_co_a_vs_bound_co_b`, `//@ revisions: bound_a_vs_free_x`, `//@ revisions: free_x_vs_free_x`, `//@ revisions: free_x_vs_free_y`, `//@ revisions: free_inv_x_vs_free_inv_y`, `//@ revisions: bound_a_b_vs_bound_a`, `//@ revisions: bound_co_a_b_vs_bound_co_a`, `//@ revisions: bound_contra_a_contra_b_ret_co_a`, `//@ revisions: bound_co_a_co_b_ret_contra_a`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `111` line(s), `4` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
