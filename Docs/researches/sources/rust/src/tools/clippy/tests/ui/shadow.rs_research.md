# Research: sources/rust/src/tools/clippy/tests/ui/shadow.rs

## Purpose

This Clippy UI fixture exercises `shadow_reuse` behavior around shadowing where a new binding reuses a previous name. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `let_unit_value, needless_ifs, redundant_guards, redundant_locals, shadow_reuse, shadow_same, and shadow_unrelated`.
- Expected diagnostic markers target: `shadow_reuse, shadow_same, and shadow_unrelated`.
- Local data structures/types include `Nothing, Issue13795, and S`.
- Functions and methods used as scenarios include `shadow_same, shadow_reuse, shadow_reuse_macro, shadow_unrelated, syntax, f, negative, foo, question_mark, foo1, foo2, ice_8748, shadow_closure, issue13795, and ... 2 more`.
- Macros under test include `reuse`.
- Harness attributes/directives include `//@aux-build:proc_macro_derive.rs, #![warn(clippy::shadow_same, clippy::shadow_reuse, clippy::shadow_unrelated)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `shadow_reuse`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `shadow_same, shadow_reuse, shadow_reuse_macro, shadow_unrelated, syntax, and f`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 25, 27, 29, 31, 37, 39, 41, 43 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, async contexts, generic parameters and lifetime cases, Vec allocation or collection cases, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- Notable imports/externs: `extern crate proc_macro_derive`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `shadow_reuse` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macro_derive.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `shadow_same, and shadow_unrelated` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 185 source lines; 26 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `let_unit_value, needless_ifs, redundant_guards, redundant_locals, shadow_reuse, shadow_same, and shadow_unrelated`.
- Expected-failure signal comes from 26 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
