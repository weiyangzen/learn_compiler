# Research: sources/rust/src/tools/clippy/tests/ui/serde.rs

## Purpose

This Clippy UI fixture exercises `serde_api_misuse` behavior around Serde Visitor implementations that override owned string visits without borrowed string visits. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_lifetimes, and serde_api_misuse`.
- Expected diagnostic markers target: `serde_api_misuse`.
- Local data structures/types include `A, Value, and B`.
- Functions and methods used as scenarios include `expecting, visit_str, visit_string, and main`.
- Impl blocks exercise `serde::de::Visitor<'de> for A, and serde::de::Visitor<'de> for B`.
- Harness attributes/directives include `#![warn(clippy::serde_api_misuse)], and #![allow(dead_code, clippy::needless_lifetimes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `serde_api_misuse`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `expecting, visit_str, visit_string, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 40 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers generic parameters and lifetime cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and external `serde` crate.
- Notable imports/externs: `extern crate serde`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `serde_api_misuse` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 48 source lines; 1 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_lifetimes, and serde_api_misuse`.
- Expected-failure signal comes from 1 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
