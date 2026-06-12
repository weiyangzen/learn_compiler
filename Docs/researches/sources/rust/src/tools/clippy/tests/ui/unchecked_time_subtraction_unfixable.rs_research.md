# Research: sources/rust/src/tools/clippy/tests/ui/unchecked_time_subtraction_unfixable.rs

## Purpose

This Clippy UI fixture exercises `unchecked_time_subtraction` behavior around time subtraction that can panic or underflow. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `unchecked_time_subtraction`.
- Expected diagnostic markers target: `unchecked_time_subtraction`.
- Functions and methods used as scenarios include `main, and issue16499`.
- Harness attributes/directives include `#![warn(clippy::unchecked_time_subtraction)], and //@no-rustfix`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `unchecked_time_subtraction`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, and issue16499`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 13, 14, 20, 21, 26, 28, 30 bind diagnostics to exact statements or item declarations.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::time::{Duration, Instant}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `unchecked_time_subtraction` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.

## Test/Build Signals

- Build/test signal: 31 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `unchecked_time_subtraction`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.
