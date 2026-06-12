# Research: sources/rust/src/tools/clippy/tests/ui/single_match_else.rs

## Purpose

This Clippy UI fixture exercises `single_match_else` behavior around match expressions with one meaningful arm and a catch-all. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_return, no_effect, single_match_else, and uninlined_format_args`.
- Expected diagnostic markers target: `single_match_else`.
- Local data structures/types include `ExprNode`.
- Functions and methods used as scenarios include `unwrap_addr, main, issue_10808, and irrefutable_match`.
- Macros under test include `unwrap_addr`.
- Harness attributes/directives include `//@aux-build: proc_macros.rs, //@require-annotations-for-level: WARN, #![warn(clippy::single_match_else)], and #![allow(unused, clippy::needless_return, clippy::no_effect, clippy::uninlined_format_args)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `single_match_else`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `unwrap_addr, main, issue_10808, and irrefutable_match`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 25, 91, 101, 111, 112, 123, 133, 147 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, local macros, const contexts, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `extern crate proc_macros, use proc_macros::with_span, use std::convert::Infallible, and use std::borrow::Cow`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `single_match_else` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build: proc_macros.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 233 source lines; 12 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_return, no_effect, single_match_else, and uninlined_format_args`.
- Expected-failure signal comes from 12 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
