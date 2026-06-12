# Research: sources/rust/tests/ui/trimmed-paths/doc-hidden.rs

## Purpose

This file is a focused Rust UI test for trimmed diagnostic paths, covering path shortening in diagnostics, visibility through doc-hidden helpers, and external crate/module name rendering. In the subset-B research scope it represents trimmed diagnostic paths coverage. The expected mode is a compile-fail UI test with 2 annotated expected error(s). Expected diagnostics exercise: `mismatched types [E0308]`.

## Important APIs and Data Structures

The file's significant declarations are: structs: `ActuallyPub`, `ActuallyPubInHiddenMod`, `ActuallyPubInPubMod`, `DocHidden`, `DocHiddenInHiddenMod`, and `DocHiddenInPubMod`; functions: `main`, `uses_helper`, and `uses_local`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 68 lines and 42 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `use local::{ActuallyPub, DocHidden}`, `use local::pub_mod::{ActuallyPubInPubMod, DocHiddenInPubMod}`, `use local::hidden_mod::{ActuallyPubInHiddenMod, DocHiddenInHiddenMod}`, `use helper::{ActuallyPub, DocHidden}`, `use helper::pub_mod::{ActuallyPubInPubMod, DocHiddenInPubMod}`, and `use helper::hidden_mod::{ActuallyPubInHiddenMod, DocHiddenInHiddenMod}`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is path shortening in diagnostics, visibility through doc-hidden helpers, and external crate/module name rendering.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/trimmed-paths/doc-hidden.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for trimmed diagnostic paths: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 9 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising trimmed diagnostic paths into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/trimmed-paths/doc-hidden.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `edition: 2024`, `aux-crate: helper=doc_hidden_helper.rs`, `ERROR mismatched types [E0308]`, and `ERROR mismatched types [E0308]`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
