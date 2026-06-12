# Research: sources/rust/tests/ui/impl-restriction/recover-incorrect-impl-restriction.rs

## Purpose
When users get the keyword order wrong, the compiler currently emits a generic "unexpected token" error, which is not very helpful. In the future, we could improve diagnostics by detecting misordered keywords and suggesting the correct order. It belongs to the `impl restriction syntax` cluster and exercises feature-gated restricted impl headers, resolution, recovery, and external-crate interactions. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of constants/statics `impl`, `unsafe`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `1` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_restriction, auto_traits, const_trait_impl)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- unstable feature gates: `impl_restriction, auto_traits, const_trait_impl`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with feature-gated restricted impl headers, resolution, recovery, and external-crate interactions.

## Risks
- Compiler changes around feature-gated restricted impl headers, resolution, recovery, and external-crate interactions can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Unsafe code or unsafe traits in the fixture may mask whether a failure comes from the target feature or from safety-checking changes.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `29` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
