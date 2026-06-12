# Research: sources/rust/tests/ui/half-open-range-patterns/half-open-range-pats-semantics.rs

## Purpose
Test half-open range patterns against their expression equivalents via `.contains(...)` and make sure the dynamic semantics match. It belongs to the `half-open range pattern parsing and semantics` cluster and exercises pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `yes!`; constants/statics `NU8`, `NI16`, `E16`, `E32`, `E64`, `E128`; functions `range_to_inclusive`, `range_to`, `range_from`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `139` range-pattern token occurrence(s), `1` `match` expression(s), `115` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(unreachable_patterns)]`, `#![feature(cfg_target_has_reliable_f16_f128)]`, `#![cfg_attr(target_has_reliable_f16, feature(f16))]`, `#![cfg_attr(target_has_reliable_f128, feature(f128))]`, `#[cfg(target_has_reliable_f16)]`, `#[cfg(target_has_reliable_f128)]`, `#[cfg(target_has_reliable_f16)]`, `#[cfg(target_has_reliable_f128)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `yes!`.
- Runtime assertions or const-evaluable assertions provide `115` direct behavioral check(s).

## Dependencies
- unstable feature gates: `cfg_target_has_reliable_f16_f128`
- compile flags: `--check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f128)`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax.

## Risks
- Compiler changes around pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Conditional compilation means some checks only execute on targets with the requested capabilities.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`, `//@ compile-flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f128)`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `225` line(s), `4` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
