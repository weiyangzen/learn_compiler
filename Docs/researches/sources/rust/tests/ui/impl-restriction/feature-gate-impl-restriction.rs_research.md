# Research: sources/rust/tests/ui/impl-restriction/feature-gate-impl-restriction.rs

## Purpose
auto traits cannot be const, so we do not include these combinations in the test. It belongs to the `impl restriction syntax` cluster and exercises feature-gated restricted impl headers, resolution, recovery, and external-crate interactions. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of mostly inline expressions, attributes, and expected-diagnostic annotations.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![cfg_attr(with_gate, feature(impl_restriction))]`, `#![feature(auto_traits, const_trait_impl)]`, `#[cfg(false)]`, `#[cfg(false)]`, `#[cfg(false)]`, `#[cfg(false)]`, `#[cfg(false)]`, `#[cfg(false)]`.

## Control Flow
- There is no required runtime entry path; the harness compiles or checks the item graph and validates success or annotated diagnostics.

## Dependencies
- unstable feature gates: `auto_traits, const_trait_impl`
- compile flags: `--crate-type=lib`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with feature-gated restricted impl headers, resolution, recovery, and external-crate interactions.

## Risks
- Compiler changes around feature-gated restricted impl headers, resolution, recovery, and external-crate interactions can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Conditional compilation means some checks only execute on targets with the requested capabilities.
- Unsafe code or unsafe traits in the fixture may mask whether a failure comes from the target feature or from safety-checking changes.

## Test and Build Signals
- Compiletest directives present: `//@ compile-flags: --crate-type=lib`, `//@ revisions: with_gate without_gate`, `//@[with_gate] check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `42` line(s), `0` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
