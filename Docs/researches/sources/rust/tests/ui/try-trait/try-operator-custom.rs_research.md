# Research: sources/rust/tests/ui/try-trait/try-operator-custom.rs

## Purpose

This file is a focused Rust UI test for `Try` trait and question-mark behavior, covering `?`, residual conversion, `Option`/`Result`/`Poll`, custom `Try` implementations, yeet expressions, and diagnostic quality. In the subset-B research scope it represents `Try` trait and question-mark behavior coverage. The expected mode is a run-pass UI test. It enables unstable feature gate(s) `try_trait_v2`, and `try_trait_v2_residual`.

## Important APIs and Data Structures

The file's significant declarations are: enums: `MyResult`, and `Never`; type aliases: `Output`, `Residual`, `ResultResidual`, and `TryType`; functions: `branch`, `f`, `from_output`, `from_residual`, `g`, `h`, `i`, and `main`; impls: `MyResult`, and `Result`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `feature(try_trait_v2)`, and `feature(try_trait_v2_residual)`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to the `main` entry point and helper functions; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 101 lines and 83 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `use std::ops::{ControlFlow, FromResidual, Residual, Try}`. Direct standard-library paths used in the file include `std::convert::Infallible`, and `std::ops::`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is `?`, residual conversion, `Option`/`Result`/`Poll`, custom `Try` implementations, yeet expressions, and diagnostic quality.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/try-trait/try-operator-custom.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for `Try` trait and question-mark behavior: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 16 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising `Try` trait and question-mark behavior into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/try-trait/try-operator-custom.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `run-pass`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
