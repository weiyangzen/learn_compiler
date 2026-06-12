# Research: sources/rust/tests/ui/type-alias-enum-variants/enum-variant-priority-higher-than-other-inherent.rs

## Purpose

This file is a focused Rust UI test for enum variants through type aliases, covering name resolution, generic arguments, pattern paths, namespace priority, and alias-vs-variant diagnostics. In the subset-B research scope it represents enum variants through type aliases coverage. The expected mode is a compile-fail UI test with 2 annotated expected error(s). Expected diagnostics exercise: `mismatched types`; `this enum variant takes 1 argument but 0 arguments were supplied`.

## Important APIs and Data Structures

The file's significant declarations are: enums: `E`, and `E2`; functions: `V`, and `main`; impls: `E`, and `E2`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 23 lines and 16 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

The test relies on the Rust prelude, local declarations, and standard compiler test harness behavior rather than explicit imports. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is name resolution, generic arguments, pattern paths, namespace priority, and alias-vs-variant diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/type-alias-enum-variants/enum-variant-priority-higher-than-other-inherent.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for enum variants through type aliases: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 6 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising enum variants through type aliases into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/type-alias-enum-variants/enum-variant-priority-higher-than-other-inherent.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. There are no explicit compiletest annotations in the source body beyond the default UI-test behavior. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
