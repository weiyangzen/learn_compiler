# Research: sources/rust/tests/ui/impl-trait/alias-liveness/tait-hidden-erased-unsoundness-2.rs

## Purpose
This test should never pass! It belongs to the `opaque type lifetime liveness` cluster and exercises RPIT/TAIT hidden-type lifetime capture and erased-region soundness. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Captures`; structs `MyTy`; type aliases `Step1`, `Step2`; functions `step1`, `step2`, `step3`, `is_send`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Step1)]`, `#[define_opaque(Step2)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `type_alias_impl_trait`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with RPIT/TAIT hidden-type lifetime capture and erased-region soundness.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around RPIT/TAIT hidden-type lifetime capture and erased-region soundness can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Unsafe code or unsafe traits in the fixture may mask whether a failure comes from the target feature or from safety-checking changes.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR hidden type for \`Step2<'a>\` captures lifetime that does not appear in bounds`.
- Local metrics: `36` line(s), `5` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
