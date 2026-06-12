# Research: sources/rust/src/tools/clippy/tests/ui/single_char_add_str.rs

## Purpose

This Clippy UI fixture exercises `single_char_add_str` behavior around adding a one-character string slice instead of a char. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_raw_string_hashes, needless_raw_strings, and single_char_add_str`.
- Expected diagnostic markers target: `single_char_add_str`.
- Functions and methods used as scenarios include `main`.
- Macros under test include `get_string`.
- Harness attributes/directives include `#![warn(clippy::single_char_add_str)], and #![allow(clippy::needless_raw_strings, clippy::needless_raw_string_hashes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `single_char_add_str`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 15, 17, 23, 25, 27, 31, 34, 36 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, const contexts, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `single_char_add_str` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 76 source lines; 21 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_raw_string_hashes, needless_raw_strings, and single_char_add_str`.
- Expected-failure signal comes from 21 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
