# Research: sources/rust/src/tools/clippy/tests/ui/unchecked_time_subtraction.rs

## Purpose

This Clippy UI fixture exercises `unchecked_time_subtraction` behavior around time subtraction that can panic or underflow. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `unchecked_time_subtraction`.
- Expected diagnostic markers target: `unchecked_time_subtraction`.
- Functions and methods used as scenarios include `main, issue16230, issue16234, and issue16499`.
- Macros under test include `duration`.
- Harness attributes/directives include `#![warn(clippy::unchecked_time_subtraction)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `unchecked_time_subtraction`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, issue16230, issue16234, and issue16499`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 10, 13, 16, 19, 26, 31, 35, 42 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `use std::time::{Duration, Instant}, and use std::ops::Sub as _`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `unchecked_time_subtraction` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.

## Test/Build Signals

- Build/test signal: 70 source lines; 11 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `unchecked_time_subtraction`.
- Expected-failure signal comes from 11 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
