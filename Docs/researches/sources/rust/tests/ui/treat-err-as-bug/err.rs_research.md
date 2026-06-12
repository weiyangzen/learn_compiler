# Research: sources/rust/tests/ui/treat-err-as-bug/err.rs

## Purpose

This file is a focused Rust UI test for `-Z treat-err-as-bug` diagnostics, covering compiler error escalation, delayed bugs, panic handling, and diagnostic robustness under forced internal-error settings. In the subset-B research scope it represents `-Z treat-err-as-bug` diagnostics coverage. The expected mode is a compile-fail UI test with 1 annotated expected error(s). Expected diagnostics exercise: `attempt to compute `0_u32 - 1_u32`, which would overflow`.

## Important APIs and Data Structures

The file's significant declarations are: top-level declarations: none beyond expressions, imports, attributes, or expected-error fixtures. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `crate_type = "rlib"`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to helper functions or type-level declarations without a meaningful runtime entry point; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 13 lines and 2 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

The test relies on the Rust prelude, local declarations, and standard compiler test harness behavior rather than explicit imports. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is compiler error escalation, delayed bugs, panic handling, and diagnostic robustness under forced internal-error settings.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/treat-err-as-bug/err.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for `-Z treat-err-as-bug` diagnostics: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 0 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising `-Z treat-err-as-bug` diagnostics into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/treat-err-as-bug/err.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `compile-flags: -Ztreat-err-as-bug`, `failure-status: 101`, `normalize-stderr: "note: .*\n\n" -> ""`, `normalize-stderr: "thread 'rustc'.*panicked.*:\n.*\n" -> ""`, `rustc-env:RUST_BACKTRACE=0`, and `ERROR attempt to compute `0_u32 - 1_u32`, which would overflow`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
