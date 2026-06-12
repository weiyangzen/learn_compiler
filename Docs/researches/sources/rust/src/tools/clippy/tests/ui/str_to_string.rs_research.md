# Research: sources/rust/src/tools/clippy/tests/ui/str_to_string.rs

## Purpose

This Clippy UI fixture exercises `str_to_string` behavior around str::to_string usage where to_owned can be preferred. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `str_to_string`.
- Expected diagnostic markers target: `str_to_string`.
- Local data structures/types include `GenericWrapper`.
- Functions and methods used as scenarios include `main, issue16271, mapper, issue16511, and no_lint_non_str`.
- Impl blocks exercise `GenericWrapper<T>`.
- Macros under test include `t`.
- Harness attributes/directives include `#![warn(clippy::str_to_string)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `str_to_string`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, issue16271, mapper, issue16511, and no_lint_non_str`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 5, 9, 23, 36, 39, 48, 52 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, generic parameters and lifetime cases, panic/test attribute behavior, Vec allocation or collection cases, string/slice cases, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `str_to_string` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 58 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `str_to_string`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
