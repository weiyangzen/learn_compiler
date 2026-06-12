# Research: sources/rust/tests/ui/impl-trait/auto-trait-leakage/auto-trait-coherence.rs

## Purpose
Tests that type alias impls traits do not leak auto-traits for the purposes of coherence checking. It belongs to the `opaque auto-trait leakage` cluster and exercises auto-trait inference, coherence, and hidden-type leakage through `impl Trait`. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `OpaqueTrait`, `AnotherTrait`; structs `D`; type aliases `OpaqueType`; functions `mk_opaque`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(type_alias_impl_trait)]`, `#[define_opaque(OpaqueType)]`, `#[derive(Debug)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `type_alias_impl_trait`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with auto-trait inference, coherence, and hidden-type leakage through `impl Trait`.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around auto-trait inference, coherence, and hidden-type leakage through `impl Trait` can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR conflicting implementations of trait \`AnotherTrait\` for type \`D<_>\``.
- Local metrics: `26` line(s), `2` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
