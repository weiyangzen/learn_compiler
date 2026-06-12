# Research: sources/rust/tests/ui/impl-trait/in-trait/alias-bounds-when-not-wf.rs

## Purpose
For `W<A<usize>>` to be WF, `A<usize>: Sized` must hold. However, when assembling alias bounds for `A<usize>`, we try to normalize it, but it doesn't hold because `usize: Foo` doesn't hold. Therefore we ICE, because we don't expect to still encounter weak types in `assemble_alias_bound_candidates_recur`. It belongs to the `return-position `impl Trait` in traits` cluster and exercises trait method opaque returns, refining impl-trait linting, binder anonymization, and associated bounds. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Foo`; structs `W`; type aliases `A`; functions `hello`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(lazy_type_alias)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `2` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `lazy_type_alias`
- compile flags: `-Znext-solver`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with trait method opaque returns, refining impl-trait linting, binder anonymization, and associated bounds.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around trait method opaque returns, refining impl-trait linting, binder anonymization, and associated bounds can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- Compiletest directives present: `//@ compile-flags: -Znext-solver`.
- Expected diagnostics include: `ERROR: the trait bound \`usize: Foo\` is not satisfied`.
- Local metrics: `18` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
