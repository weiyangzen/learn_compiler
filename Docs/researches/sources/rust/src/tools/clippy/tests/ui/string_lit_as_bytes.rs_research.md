# Research: sources/rust/src/tools/clippy/tests/ui/string_lit_as_bytes.rs

## Purpose

This Clippy UI fixture exercises `string_lit_as_bytes` behavior around byte access on string literals. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_raw_string_hashes, and string_lit_as_bytes`.
- Expected diagnostic markers target: `string_lit_as_bytes`.
- Functions and methods used as scenarios include `str_lit_as_bytes, and main`.
- Macros under test include `b`.
- Harness attributes/directives include `//@aux-build:macro_rules.rs, #![allow(clippy::needless_raw_string_hashes, dead_code, unused_variables)], and #![warn(clippy::string_lit_as_bytes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `string_lit_as_bytes`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `str_lit_as_bytes, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 12, 18, 21, 24, 26, 44, 47 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, const contexts, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- Notable imports/externs: `extern crate macro_rules`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `string_lit_as_bytes` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:macro_rules.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 56 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_raw_string_hashes, and string_lit_as_bytes`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
