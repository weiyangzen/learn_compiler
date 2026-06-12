# Research: sources/rust/tests/ui/impl-restriction/trait-alias-cannot-be-impl-restricted.rs

## Purpose
This file is a diagnostic UI test Rust UI test for impl restriction syntax. It belongs to the `impl restriction syntax` cluster and exercises feature-gated restricted impl headers, resolution, recovery, and external-crate interactions. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_restriction, auto_traits, const_trait_impl, trait_alias)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `5` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `impl_restriction, auto_traits, const_trait_impl, trait_alias`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with feature-gated restricted impl headers, resolution, recovery, and external-crate interactions.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around feature-gated restricted impl headers, resolution, recovery, and external-crate interactions can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Unsafe code or unsafe traits in the fixture may mask whether a failure comes from the target feature or from safety-checking changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR trait aliases cannot be \`auto\``; `ERROR trait aliases cannot be \`unsafe\``.
- Local metrics: `19` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
