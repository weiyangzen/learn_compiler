# Research: sources/rust/tests/ui/impl-trait/hidden-type-is-opaque-2.rs

## Purpose
This doesn't work, because we don't flow information from opaque types into function arguments via the function's generic parameters. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `ContFn`; structs `Thunk`, `Continuation`; type aliases `Tait`; functions `reify_as`, `reify_as_tait`, `new`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `2` closure literal(s).
- Crate/item attributes steer the test through `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Tait)]`, `#[must_use]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `2` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `type_alias_impl_trait`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: default next`, `//@[next] compile-flags: -Znext-solver`.
- Expected diagnostics include: `ERROR type annotations needed`.
- Local metrics: `50` line(s), `4` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
