# Research: sources/rust/src/tools/clippy/tests/ui/swap.rs

## Purpose

This Clippy UI fixture exercises `manual_swap` behavior around manual variable swapping. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `disallowed_names, let_and_return, no_effect, redundant_clone, redundant_locals, and useless_vec`.
- Expected diagnostic markers target: `manual_swap`.
- Local data structures/types include `Foo, Bar, S1, S2, S3, and Target`.
- Functions and methods used as scenarios include `field, array, slice, unswappable_slice, vec, xor_swap_locals, xor_field_swap, xor_slice_swap, xor_no_swap, xor_unswappable_slice, distinct_slice, main, issue_8154, deref, and ... 4 more`.
- Impl blocks exercise `std::ops::Deref for S2, and std::ops::DerefMut for S2`.
- Macros under test include `test_slice`.
- Harness attributes/directives include `//@aux-build: macro_rules.rs, and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `manual_swap`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `field, array, slice, unswappable_slice, vec, and xor_swap_locals`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 24, 37, 47, 67, 79, 88, 97, 127 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, const contexts, trait or impl resolution, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `extern crate macro_rules`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `manual_swap` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build: macro_rules.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 257 source lines; 18 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `disallowed_names, let_and_return, no_effect, redundant_clone, redundant_locals, and useless_vec`.
- Expected-failure signal comes from 18 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
