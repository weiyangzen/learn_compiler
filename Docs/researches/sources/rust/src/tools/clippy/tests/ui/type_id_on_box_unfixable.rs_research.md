# Research: sources/rust/src/tools/clippy/tests/ui/type_id_on_box_unfixable.rs

## Purpose

This Clippy UI fixture exercises `type_id_on_box` behavior around TypeId queries on Box containers instead of boxed values. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `type_id_on_box`.
- Expected diagnostic markers target: `type_id_on_box`.
- Local data structures/types include `AnySubTrait, AnySubSubTrait, and NormalTrait`.
- Functions and methods used as scenarios include `main`.
- Impl blocks exercise `AnySubTrait for T, AnySubSubTrait for T, and NormalTrait for T`.
- Harness attributes/directives include `#![warn(clippy::type_id_on_box)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `type_id_on_box`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 26, 30 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers generic parameters and lifetime cases, and trait or impl resolution so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::any::{Any, TypeId}, and use std::ops::Deref`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `type_id_on_box` and related lint interactions.
- Rustfix integration signal: filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.

## Test/Build Signals

- Build/test signal: 31 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `type_id_on_box`.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: filename marks this as an unfixable or non-rustfix fixture.
