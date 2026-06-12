# Research: sources/rust/tests/ui/impl-trait/in-ctfe/fully_monomorphic_const_eval.rs

## Purpose
! This test ensures that we do look at the hidden types of ! opaque types during const eval in order to obtain the exact type ! of associated types. It belongs to the ``impl Trait` during const evaluation` cluster and exercises opaque type revealing in consts, enum discriminants, array lengths, promotion, and match usefulness. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `MyTrait`; structs `Foo`; constants/statics `ASSOC`, `fn`, `NEED_REVEAL_ALL`; functions `yeet`, `output`, `promote_div`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type revealing in consts, enum discriminants, array lengths, promotion, and match usefulness.

## Risks
- Compiler changes around opaque type revealing in consts, enum discriminants, array lengths, promotion, and match usefulness can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `29` line(s), `4` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
