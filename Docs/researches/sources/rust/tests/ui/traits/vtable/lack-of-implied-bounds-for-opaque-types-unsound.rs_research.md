# Research: sources/rust/tests/ui/traits/vtable/lack-of-implied-bounds-for-opaque-types-unsound.rs

## Purpose

This file is a focused Rust UI test for trait object vtable behavior, covering method dispatch tables, supertrait ordering, marker/auto-trait composition, and dyn-compatibility diagnostics. In the subset-B research scope it represents trait object vtable behavior coverage. The expected mode is a run-pass UI test.

## Important APIs and Data Structures

The file's significant declarations are: traits: `Bound`, `ImpossiblePredicates`, `ReqWf`, and `Trait`; structs: `Inv`; type aliases: `Assoc`; functions: `call_me`, `main`, `mk_opaque`, and `mk_trait_object`; impls: `F`, `ImpossiblePredicates`, `Inv`, `ReqWf`, and `T`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `allow(warnings)`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 48 lines and 31 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

The test relies on the Rust prelude, local declarations, and standard compiler test harness behavior rather than explicit imports. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is method dispatch tables, supertrait ordering, marker/auto-trait composition, and dyn-compatibility diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/traits/vtable/lack-of-implied-bounds-for-opaque-types-unsound.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for trait object vtable behavior: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 15 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising trait object vtable behavior into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/traits/vtable/lack-of-implied-bounds-for-opaque-types-unsound.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `run-pass`, `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, and `[next] compile-flags: -Znext-solver`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
