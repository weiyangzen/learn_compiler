# Research: sources/rust/src/tools/clippy/tests/ui/size_of_ref.rs

## Purpose

This Clippy UI fixture exercises `size_of_ref` behavior around size_of_val/size_of on references instead of referents. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `size_of_ref`.
- Expected diagnostic markers target: `size_of_ref`.
- Local data structures/types include `S`.
- Functions and methods used as scenarios include `main, and size`.
- Impl blocks exercise `S`.
- Harness attributes/directives include `#![allow(unused)], and #![warn(clippy::size_of_ref)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `size_of_ref`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, and size`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 14, 17, 29 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers trait or impl resolution, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::mem::size_of_val`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `size_of_ref` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 31 source lines; 3 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `size_of_ref`.
- Expected-failure signal comes from 3 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
