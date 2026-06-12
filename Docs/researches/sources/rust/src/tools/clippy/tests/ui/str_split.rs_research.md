# Research: sources/rust/src/tools/clippy/tests/ui/str_split.rs

## Purpose

This Clippy UI fixture exercises `str_split` behavior around string splitting patterns with clearer APIs. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `single_char_pattern, and str_split_at_newline`.
- Expected diagnostic markers target: `str_split_at_newline`.
- Local data structures/types include `NotStr, DerefsIntoNotStr, Target, and DerefsIntoStr`.
- Functions and methods used as scenarios include `trim, deref, and main`.
- Impl blocks exercise `NotStr<'a>, Deref for DerefsIntoNotStr<'a>, and Deref for DerefsIntoStr<'a>`.
- Macros under test include `trim_split, and make_str`.
- Harness attributes/directives include `#![warn(clippy::str_split_at_newline)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `str_split`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `trim, deref, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 59, 62, 64, 68, 71, 73, 78, 81 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, generic parameters and lifetime cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `use std::ops::Deref`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `str_split` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `str_split_at_newline` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 154 source lines; 10 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `single_char_pattern, and str_split_at_newline`.
- Expected-failure signal comes from 10 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
