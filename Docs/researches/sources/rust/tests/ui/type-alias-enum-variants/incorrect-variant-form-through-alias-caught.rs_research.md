# Research: sources/rust/tests/ui/type-alias-enum-variants/incorrect-variant-form-through-alias-caught.rs

## Purpose

This file is a focused Rust UI test for enum variants through type aliases, covering name resolution, generic arguments, pattern paths, namespace priority, and alias-vs-variant diagnostics. In the subset-B research scope it represents enum variants through type aliases coverage. The expected mode is a compile-fail UI test with 5 annotated expected error(s). Expected diagnostics exercise: `expected function, found enum variant `Alias::Unit``; `expected tuple struct or tuple variant, found struct variant `Alias::Braced` [E0164]`; `expected tuple struct or tuple variant, found unit variant `Alias::Unit` [E0164]`; `expected unit struct, unit variant or constant, found struct variant `Alias::Braced` [E0533]`; `expected value, found struct variant `Alias::Braced` [E0533]`.

## Important APIs and Data Structures

The file's significant declarations are: enums: `Enum`; type aliases: `Alias`; functions: `main`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 19 lines and 9 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

The test relies on the Rust prelude, local declarations, and standard compiler test harness behavior rather than explicit imports. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is name resolution, generic arguments, pattern paths, namespace priority, and alias-vs-variant diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/type-alias-enum-variants/incorrect-variant-form-through-alias-caught.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for enum variants through type aliases: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 3 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising enum variants through type aliases into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/type-alias-enum-variants/incorrect-variant-form-through-alias-caught.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `ERROR expected value, found struct variant `Alias::Braced` [E0533]`, `ERROR expected unit struct, unit variant or constant, found struct variant `Alias::Braced` [E0533]`, `ERROR expected tuple struct or tuple variant, found struct variant `Alias::Braced` [E0164]`, `ERROR expected function, found enum variant `Alias::Unit``, and `ERROR expected tuple struct or tuple variant, found unit variant `Alias::Unit` [E0164]`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
