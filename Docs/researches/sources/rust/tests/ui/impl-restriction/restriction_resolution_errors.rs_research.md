# Research: sources/rust/tests/ui/impl-restriction/restriction_resolution_errors.rs

## Purpose
We do not use crate-relative paths here, since we follow the "uniform paths" approach used for type/expression paths. It belongs to the `impl restriction syntax` cluster and exercises feature-gated restricted impl headers, resolution, recovery, and external-crate interactions. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of enums `E`, `G`, `I`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_restriction)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Compiletest first builds the declared auxiliary crate(s), then compiles this file against those exported names or macros.

## Dependencies
- explicit `extern crate` imports: `external_impl_restriction`
- notable `use` paths include `m1 as m2`, `crate::m3 as m6`, `crate::m3::E as m7`
- unstable feature gates: `impl_restriction`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with feature-gated restricted impl headers, resolution, recovery, and external-crate interactions.
- Its integration contract includes the named auxiliary crate(s), so exported macro hygiene or item identity across crate boundaries is part of the test surface.

## Risks
- Compiler changes around feature-gated restricted impl headers, resolution, recovery, and external-crate interactions can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Cross-crate fixtures are sensitive to crate names, exported macro contexts, and the order in which compiletest builds support crates.

## Test and Build Signals
- Compiletest directives present: `//@ aux-build: external-impl-restriction.rs`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `89` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
