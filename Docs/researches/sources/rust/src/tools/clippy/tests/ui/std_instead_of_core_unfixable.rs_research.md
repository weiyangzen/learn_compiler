# Research: sources/rust/src/tools/clippy/tests/ui/std_instead_of_core_unfixable.rs

## Purpose

This Clippy UI fixture exercises `std_instead_of_core` behavior around std imports where core would suffice. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `std_instead_of_alloc, and std_instead_of_core`.
- Expected diagnostic markers target: `std_instead_of_alloc, and std_instead_of_core`.
- Functions and methods used as scenarios include `issue14982, and issue15143`.
- Harness attributes/directives include `#![warn(clippy::std_instead_of_core)], #![warn(clippy::std_instead_of_alloc)], and #![allow(unused_imports)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `std_instead_of_core`.
- Scenario flow is distributed through `issue14982, and issue15143`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 14, 15 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::{collections::HashMap, hash::Hash}, and use std::{error::Error, vec::Vec, fs::File}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `std_instead_of_core` and related lint interactions.
- Rustfix integration signal: filename marks this as an unfixable or non-rustfix fixture.
- The test also guards interactions with secondary diagnostics `std_instead_of_alloc` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 16 source lines; 3 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `std_instead_of_alloc, and std_instead_of_core`.
- Expected-failure signal comes from 3 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: filename marks this as an unfixable or non-rustfix fixture.
