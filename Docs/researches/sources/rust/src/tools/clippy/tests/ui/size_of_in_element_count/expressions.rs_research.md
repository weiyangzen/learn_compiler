# Research: sources/rust/src/tools/clippy/tests/ui/size_of_in_element_count/expressions.rs

## Purpose

This Clippy UI fixture exercises `size_of_in_element_count` behavior around pointer offset/count expressions that divide by element size redundantly. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `ptr_offset_with_cast, and size_of_in_element_count`.
- Expected diagnostic markers target: `size_of_in_element_count`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `#![warn(clippy::size_of_in_element_count)], and #![allow(clippy::ptr_offset_with_cast)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `size_of_in_element_count`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 16, 20, 24, 34 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, and const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::mem::{size_of, size_of_val}, and use std::ptr::{copy, copy_nonoverlapping, write_bytes}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `size_of_in_element_count` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 38 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `ptr_offset_with_cast, and size_of_in_element_count`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
