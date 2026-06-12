# Research: sources/rust/tests/ui/half-open-range-patterns/half-open-range-pats-thir-lower-empty.rs

## Purpose
This file is a diagnostic UI test Rust UI test for half-open range pattern parsing and semantics. It belongs to the `half-open range pattern parsing and semantics` cluster and exercises pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `m!`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `15` range-pattern token occurrence(s), `1` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(f128)]`, `#![feature(f16)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `m!`.
- The negative path is explicit: `15` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `f128`, `f16`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around pattern parsing, usefulness, THIR lowering, and value matching for open-ended or half-open range syntax can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR exclusive upper bound for a range bound cannot be the minimum`.
- Local metrics: `44` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
