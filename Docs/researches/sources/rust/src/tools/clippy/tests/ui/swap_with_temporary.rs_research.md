# Research: sources/rust/src/tools/clippy/tests/ui/swap_with_temporary.rs

## Purpose

This Clippy UI fixture exercises `swap_with_temporary` behavior around manual swapping via temporary variables. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `swap_with_temporary`.
- Expected diagnostic markers are present 11 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Local data structures/types include `S, A, Wrapper, and Target`.
- Functions and methods used as scenarios include `func, func_returning_refmut, main, dont_lint_those, issue15166, a, multiple_deref, deref, and deref_mut`.
- Impl blocks exercise `A, std::ops::Deref for Wrapper<T>, and std::ops::DerefMut for Wrapper<T>`.
- Macros under test include `mac`.
- Harness attributes/directives include `#![warn(clippy::swap_with_temporary)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `swap_with_temporary`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `func, func_returning_refmut, main, dont_lint_those, issue15166, and a`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 23, 26, 29, 37, 54, 56, 58, 60 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, generic parameters and lifetime cases, trait or impl resolution, Vec allocation or collection cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), macro expansion contexts, and synchronization or interior-mutability types.
- Notable imports/externs: `use std::mem::swap, and use std::sync::Mutex`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `swap_with_temporary` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.

## Test/Build Signals

- Build/test signal: 120 source lines; 11 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `swap_with_temporary`.
- Expected-failure signal comes from 11 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
