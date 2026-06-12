# Research: sources/rust/src/tools/clippy/tests/ui/sliced_string_as_bytes.rs

## Purpose

This Clippy UI fixture exercises `sliced_string_as_bytes` behavior around byte conversion after slicing strings. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `sliced_string_as_bytes`.
- Expected diagnostic markers target: `sliced_string_as_bytes`.
- Local data structures/types include `Foo, Bar, and Output`.
- Functions and methods used as scenarios include `as_bytes, index, and main`.
- Impl blocks exercise `Bar, and Index<Range<usize>> for Foo`.
- Harness attributes/directives include `#![allow(unused)], and #![warn(clippy::sliced_string_as_bytes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `sliced_string_as_bytes`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `as_bytes, index, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 29, 31, 33 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers trait or impl resolution, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::ops::{Index, Range}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `sliced_string_as_bytes` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 43 source lines; 3 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `sliced_string_as_bytes`.
- Expected-failure signal comes from 3 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
