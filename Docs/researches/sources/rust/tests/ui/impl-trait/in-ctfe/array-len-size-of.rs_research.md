# Research: sources/rust/tests/ui/impl-trait/in-ctfe/array-len-size-of.rs

## Purpose
! Check that const eval can use the size of opaque types. It belongs to the ``impl Trait` during const evaluation` cluster and exercises opaque type revealing in consts, enum discriminants, array lengths, promotion, and match usefulness. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `NamedOpaqueType`; constants/statics `fn`; functions `returns_opaque`, `size_of_fut`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- notable `use` paths include `std::mem`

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
- Local metrics: `16` line(s), `3` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
