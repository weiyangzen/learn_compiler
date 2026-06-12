# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_else_formatting.rs

## Purpose

This Clippy UI fixture exercises `suspicious_else_formatting` behavior around else formatting that can hide control flow intent. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `if_same_then_else, let_unit_value, needless_else, needless_ifs, possible_missing_else, and suspicious_else_formatting`.
- Expected diagnostic markers target: `possible_missing_else, and suspicious_else_formatting`.
- Local data structures/types include `_Foo`.
- Functions and methods used as scenarios include `foo, and main`.
- Harness attributes/directives include `//@aux-build:proc_macro_suspicious_else_formatting.rs, #![warn(clippy::suspicious_else_formatting, clippy::possible_missing_else)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_else_formatting`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `foo, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 23, 28, 36, 45, 57, 70, 77, 106 and later bind diagnostics to exact statements or item declarations.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- Notable imports/externs: `extern crate proc_macro_suspicious_else_formatting, and use proc_macro_suspicious_else_formatting::DeriveBadSpan`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_else_formatting` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macro_suspicious_else_formatting.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `possible_missing_else` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 163 source lines; 9 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `if_same_then_else, let_unit_value, needless_else, needless_ifs, possible_missing_else, and suspicious_else_formatting`.
- Expected-failure signal comes from 9 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
