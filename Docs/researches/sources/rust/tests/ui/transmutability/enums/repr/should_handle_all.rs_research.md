# Research: sources/rust/tests/ui/transmutability/enums/repr/should_handle_all.rs

## Purpose

This file is a focused Rust UI test for experimental transmutability checking, covering `TransmuteFrom`, `Assume`, layout, validity, safety, lifetime, alignment, enum/union/struct representation, and malformed-program diagnostics. In the subset-B research scope it represents experimental transmutability checking coverage. The expected mode is a check-pass UI test. It enables unstable feature gate(s) `transmutability`.

## Important APIs and Data Structures

The file's significant declarations are: enums: `repr_c`, `repr_i128`, `repr_i16`, `repr_i32`, `repr_i64`, `repr_i8`, `repr_isize`, `repr_rust`, `repr_u128`, `repr_u16`, `repr_u32`, and `repr_u64`; functions: `duplex`, `is_maybe_transmutable`, `should_accept_primitive_reprs`, `should_accept_repr_c`, `should_accept_repr_i128`, `should_accept_repr_i16`, `should_accept_repr_i32`, `should_accept_repr_i64`, `should_accept_repr_i8`, `should_accept_repr_isize`, `should_accept_repr_rust`, and `should_accept_repr_u128`. These declarations are intentionally small compiler-test fixtures rather than reusable library APIs; their importance is in the type relationships, layout shapes, coercions, or diagnostic sites they create. Crate attributes/directives include `crate_type = "lib"`, `feature(transmutability)`, and `allow(dead_code, non_camel_case_types)`.

## Control Flow

Compilation is the main control flow: compiletest feeds this file to `rustc`, applies the embedded directives, and checks that the marked diagnostics or pass condition match. Runtime flow is limited to helper functions or type-level declarations without a meaningful runtime entry point; most assertions are expressed through type checking, trait solving, const/generic evaluation, or expected compile errors. The source has 115 lines and 97 non-comment code lines, so changes usually alter compiler behavior through declaration relationships rather than complex imperative branching.

## Dependencies

Imports and external references are `use std::mem::{Assume, TransmuteFrom}`. Direct standard-library paths used in the file include `std::mem::`. The surrounding dependency is the Rust UI test harness, including compiletest parsing of `//@` directives and `//~` error annotations. The semantic dependency is `TransmuteFrom`, `Assume`, layout, validity, safety, lifetime, alignment, enum/union/struct representation, and malformed-program diagnostics.

## Integration Points

This report is generated for `group_007282` and the source integrates with Rust's `tests/ui` suite. It is consumed by compiletest as a standalone `.rs` fixture and by the repository's research index via `Docs/researches/sources/rust/tests/ui/transmutability/enums/repr/should_handle_all.rs_research.md`. Within the compiler, it touches whichever front-end paths are needed for experimental transmutability checking: parsing, HIR lowering, type checking, trait selection, borrow/region reasoning, layout computation, or diagnostic emission depending on the declarations in this file.

## Risks

The main maintenance risk is accidental drift between the source and its expected diagnostics: adding, removing, or rewording an error can invalidate stderr expectations even when the compiler behavior is otherwise correct. Because this is a small regression-style test with 24 named declaration(s), subtle edits to trait bounds, lifetimes, repr attributes, opaque types, or coercion sites can turn the test from exercising experimental transmutability checking into a weaker smoke test. Another risk is feature-gate churn: unstable gates, diagnostic wording, and compiletest directives must stay aligned with the compiler version under test.

## Test and Build Signals

Primary signals are compiletest success for `sources/rust/tests/ui/transmutability/enums/repr/should_handle_all.rs`, matching all `//~ ERROR` annotations when present and accepting `//@ check-pass`/run-pass/build-pass directives when present. Compiletest directives and annotations include `check-pass`. A useful local check is the Rust test runner for this exact UI path, plus reviewing generated `.stderr`/`.stdout` updates if the expected diagnostics intentionally change.
