# Research: sources/rust/tests/ui/traits/vtable/empty-supertrait-with-nonempty-supersupertrait.rs

## Purpose

Regression test for #145752 Ensure that `OneTwo` contains a vptr for `TwoAgain` In the subset-B research scope it represents trait object vtable behavior coverage. The expected mode is a compile-fail UI test with 9 annotated expected error(s). Expected diagnostics exercise: `MetadataAlign,`; `MetadataDropInPlace,`; `MetadataSize,`; `Method(<dyn OneTwo as One>::one - shim(reify)),`; `Method(<dyn OneTwo as Two>::two - shim(reify)),`; `TraitVPtr(<dyn OneTwo as Two>),`; `TraitVPtr(<dyn OneTwo as TwoAgain>),`; `]`.

## Important APIs and Data Structures

The file's significant declarations are: traits: `One`, `OneTwo`, `Two`, and `TwoAgain`; type aliases: `T`; functions: `main`, `one`, and `two`; impls: `One`, `T`, and `Two`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `allow(unused)`, and `cfg_attr(dump, feature(rustc_attrs))`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 49 lines and 27 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

The test relies on the Rust prelude, local declarations, and standard compiler test harness behavior rather than explicit imports. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is method dispatch tables, supertrait ordering, marker/auto-trait composition, and dyn-compatibility diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/traits/vtable/empty-supertrait-with-nonempty-supersupertrait.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for trait object vtable behavior: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 11 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising trait object vtable behavior into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/traits/vtable/empty-supertrait-with-nonempty-supersupertrait.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `revisions: run dump`, `[run] run-pass`, and `[dump] check-fail`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
