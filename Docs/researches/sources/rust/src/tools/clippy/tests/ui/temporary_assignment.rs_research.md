# Research: sources/rust/src/tools/clippy/tests/ui/temporary_assignment.rs

## Purpose

This Clippy UI fixture exercises `temporary_assignment` behavior around assignments to temporaries or dereferenced temporaries. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_lifetimes, and temporary_assignment`.
- Expected diagnostic markers target: `temporary_assignment`.
- Local data structures/types include `TupleStruct, Struct, MultiStruct, Wrapper, Target, and ArrayStruct`.
- Functions and methods used as scenarios include `deref, deref_mut, and main`.
- Impl blocks exercise `Deref for Wrapper<'a>, and DerefMut for Wrapper<'a>`.
- Harness attributes/directives include `#![warn(clippy::temporary_assignment)], and #![allow(clippy::needless_lifetimes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `temporary_assignment`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `deref, deref_mut, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 49, 52, 58, 61 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts, and generic parameters and lifetime cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::ops::{Deref, DerefMut}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `temporary_assignment` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 77 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_lifetimes, and temporary_assignment`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
