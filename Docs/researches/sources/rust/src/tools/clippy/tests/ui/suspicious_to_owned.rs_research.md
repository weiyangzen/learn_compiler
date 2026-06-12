# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_to_owned.rs

## Purpose

This Clippy UI fixture exercises `suspicious_to_owned` behavior around to_owned calls that do not create the intended owned value. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `implicit_clone, redundant_clone, and suspicious_to_owned`.
- Expected diagnostic markers target: `implicit_clone, and suspicious_to_owned`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `#![warn(clippy::suspicious_to_owned)], #![warn(clippy::implicit_clone)], and #![allow(clippy::redundant_clone)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_to_owned`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 17, 29, 41, 53, 69, 72 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, const contexts, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and C string / FFI-adjacent APIs.
- Notable imports/externs: `use std::borrow::Cow, and use std::ffi::{CStr, c_char}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_to_owned` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `implicit_clone` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 73 source lines; 6 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `implicit_clone, redundant_clone, and suspicious_to_owned`.
- Expected-failure signal comes from 6 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
