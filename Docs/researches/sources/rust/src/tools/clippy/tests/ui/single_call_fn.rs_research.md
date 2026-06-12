# Research: sources/rust/src/tools/clippy/tests/ui/single_call_fn.rs

## Purpose

This Clippy UI fixture exercises `single_call_fn` behavior around functions called from exactly one call site. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `redundant_closure_call, and single_call_fn`.
- Expected diagnostic markers target: `single_call_fn`.
- Local data structures/types include `Trait, and S`.
- Functions and methods used as scenarios include `f, i, j, h, g, c, d, a, b, lol, lol_inner, lol2, lol2_inner, e, and ... 8 more`.
- Impl blocks exercise `S`.
- Harness attributes/directives include `//@ignore-bitwidth: 32, //@aux-build:proc_macros.rs, #![allow(clippy::redundant_closure_call, unused)], #![warn(clippy::single_call_fn)], and #![no_main]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `single_call_fn`.
- Scenario flow is distributed through `f, i, j, h, g, and c`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 14, 16, 37, 48, 94, 108 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, const contexts, generic parameters and lifetime cases, trait or impl resolution, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `extern crate proc_macros`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `single_call_fn` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@ignore-bitwidth: 32, and //@aux-build:proc_macros.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 114 source lines; 6 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `redundant_closure_call, and single_call_fn`.
- Expected-failure signal comes from 6 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
