# Research: sources/rust/tests/ui/type-alias-impl-trait/coherence/coherence.rs

## Purpose

This file is a focused Rust UI test for type alias `impl Trait`, covering opaque type defining uses, hidden-type collection, generic/lifetime constraints, coherence, normalization, and diagnostics. In the subset-B research scope it represents type alias `impl Trait` coverage. The expected mode is a compile-fail UI test with 1 annotated expected error(s). It enables unstable feature gate(s) `type_alias_impl_trait`. Expected diagnostics exercise: `only traits defined in the current crate can be implemented for arbitrary types`.

## Important APIs and Data Structures

The file's significant declarations are: traits: `LocalTrait`; type aliases: `AliasOfForeignType`; functions: `main`, and `use_alias`; impls: `AliasOfForeignType`, `LocalTrait`, and `foreign_crate::ForeignType`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `feature(type_alias_impl_trait)`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 20 lines and 11 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `extern crate foreign_crate`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is opaque type defining uses, hidden-type collection, generic/lifetime constraints, coherence, normalization, and diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/type-alias-impl-trait/coherence/coherence.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for type alias `impl Trait`: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 7 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising type alias `impl Trait` into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/type-alias-impl-trait/coherence/coherence.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `aux-build:foreign-crate.rs`, `revisions: classic next`, `[next] compile-flags: -Znext-solver`, and `ERROR only traits defined in the current crate can be implemented for arbitrary types`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
