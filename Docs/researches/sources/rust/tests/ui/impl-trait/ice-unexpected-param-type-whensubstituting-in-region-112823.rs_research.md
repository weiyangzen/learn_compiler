# Research: sources/rust/tests/ui/impl-trait/ice-unexpected-param-type-whensubstituting-in-region-112823.rs

## Purpose
test for ICE #112823 Unexpected parameter Type(Repr) when substituting in region. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Stream`, `X`; structs `Y`; type aliases `LineStream`, `LineStreamFut`; functions `line_stream`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_assoc_type)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `3` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- notable `use` paths include `std::future::Future`
- unstable feature gates: `impl_trait_in_assoc_type`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: current next`, `//@ ignore-compare-mode-next-solver (explicit revisions)`, `//@[next] compile-flags: -Znext-solver`.
- Expected diagnostics include: `ERROR type \`LineStream\` has 0 type parameters but its trait declaration has 1 type parameter`; `ERROR: unconstrained opaque type`; `ERROR method \`line_stream\` is not a member of trait \`X\``.
- Local metrics: `35` line(s), `2` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
