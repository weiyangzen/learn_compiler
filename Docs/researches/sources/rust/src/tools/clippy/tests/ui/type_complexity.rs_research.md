# Research: sources/rust/src/tools/clippy/tests/ui/type_complexity.rs

## Purpose

This Clippy UI fixture exercises `type_complexity` behavior around complex type signatures. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_pass_by_value, useless_vec, and vec_box`.
- Expected diagnostic markers target: `type_complexity`.
- Local data structures/types include `Alias, S, Ts, E, T, B, and D`.
- Functions and methods used as scenarios include `impl_method, method, def_method, test1, test2, test3, and main`.
- Impl blocks exercise `S, and T for ()`.
- Harness attributes/directives include `#![feature(associated_type_defaults)], and #![allow(clippy::needless_pass_by_value, clippy::vec_box, clippy::useless_vec)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `type_complexity`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `impl_method, method, def_method, test1, test2, and test3`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 7, 10, 14, 18, 22, 24, 29, 32 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts, trait or impl resolution, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `type_complexity` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 89 source lines; 15 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_pass_by_value, useless_vec, and vec_box`.
- Expected-failure signal comes from 15 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
