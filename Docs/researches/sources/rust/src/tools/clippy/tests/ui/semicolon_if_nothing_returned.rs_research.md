# Research: sources/rust/src/tools/clippy/tests/ui/semicolon_if_nothing_returned.rs

## Purpose

This Clippy UI fixture exercises `semicolon_if_nothing_returned` behavior around unneeded semicolons after expressions in functions that return unit. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `empty_docs, needless_late_init, redundant_closure, semicolon_if_nothing_returned, and uninlined_format_args`.
- Expected diagnostic markers target: `semicolon_if_nothing_returned`.
- Functions and methods used as scenarios include `get_unit, main, hello, basic101, closure_error, unsafe_checks_error, print_sum, foo, bar, foobar, loop_test, closure, closure_block, some_unsafe_op, and ... 6 more`.
- Macros under test include `repro`.
- Harness attributes/directives include `//@aux-build:proc_macro_attr.rs, #![warn(clippy::semicolon_if_nothing_returned)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `semicolon_if_nothing_returned`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `get_unit, main, hello, basic101, closure_error, and unsafe_checks_error`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 19, 24, 30, 37, 49 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, local macros, async contexts, string/slice cases, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `extern crate proc_macro_attr, use std::mem::MaybeUninit, and use std::ptr`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `semicolon_if_nothing_returned` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macro_attr.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 166 source lines; 5 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `empty_docs, needless_late_init, redundant_closure, semicolon_if_nothing_returned, and uninlined_format_args`.
- Expected-failure signal comes from 5 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
