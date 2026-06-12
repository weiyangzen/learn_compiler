# Research: sources/rust/tests/ui/traits/wrong-mul-method-signature.rs

## Purpose

This file is a focused Rust UI test for Rust UI compiler behavior, covering the compiler behavior encoded by this focused UI test. In the subset-B research scope it represents Rust UI compiler behavior coverage. The expected mode is a compile-fail UI test with 5 annotated expected error(s). Expected diagnostics exercise: `method `mul` has an incompatible type for trait`; `mismatched types`.

## Important APIs and Data Structures

The file's significant declarations are: structs: `Vec1`, `Vec2`, and `Vec3`; type aliases: `Output`; functions: `main`, and `mul`; impls: `Vec1`, `Vec2`, and `Vec3`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 68 lines and 41 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `use std::ops::Mul`. Direct standard-library paths used in the file include `std::ops::Mul`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is the compiler behavior encoded by this focused UI test.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/traits/wrong-mul-method-signature.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for Rust UI compiler behavior: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 9 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising Rust UI compiler behavior into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/traits/wrong-mul-method-signature.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `ERROR method `mul` has an incompatible type for trait`, `ERROR method `mul` has an incompatible type for trait`, `ERROR method `mul` has an incompatible type for trait`, `ERROR mismatched types`, and `ERROR mismatched types`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
