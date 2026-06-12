# Research: sources/rust/tests/ui/transmute/transmute-type-parameters.rs

## Purpose

This file is a focused Rust UI test for `std::mem::transmute` diagnostics, covering size/alignment checks, pointer metadata, lifetime constraints, generic type parameters, unnecessary transmutation lints, and old ICE regressions. In the subset-B research scope it represents `std::mem::transmute` diagnostics coverage. The expected mode is a compile-fail UI test with 6 annotated expected error(s). Expected diagnostics exercise: `cannot transmute between types of different sizes, or dependently-sized types`.

## Important APIs and Data Structures

The file's significant declarations are: structs: `Bad`; enums: `Worse`; functions: `f`, `g`, `h`, `i`, `j`, `k`, and `main`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 44 lines and 27 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `use std::mem::transmute`. Direct standard-library paths used in the file include `std::mem::transmute`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is size/alignment checks, pointer metadata, lifetime constraints, generic type parameters, unnecessary transmutation lints, and old ICE regressions.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/transmute/transmute-type-parameters.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for `std::mem::transmute` diagnostics: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 9 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising `std::mem::transmute` diagnostics into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/transmute/transmute-type-parameters.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `ERROR cannot transmute between types of different sizes, or dependently-sized types`, `ERROR cannot transmute between types of different sizes, or dependently-sized types`, `ERROR cannot transmute between types of different sizes, or dependently-sized types`, `ERROR cannot transmute between types of different sizes, or dependently-sized types`, `ERROR cannot transmute between types of different sizes, or dependently-sized types`, and `ERROR cannot transmute between types of different sizes, or dependently-sized types`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
