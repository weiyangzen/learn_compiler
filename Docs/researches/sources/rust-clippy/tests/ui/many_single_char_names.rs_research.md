# Research: sources/rust-clippy/tests/ui/many_single_char_names.rs
## Purpose
This listed Clippy UI source is a focused regression test for threshold behavior for many one-character bindings in one scope. It is 80 lines long and exercises `many_single_char_names` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `many_single_char_names`.
- Top-level functions include `bla`, `bindings`, `bindings2`, `shadowing`, `patterns`, `issue_3198_allow_works`, `main`.
- Enums: `Z`.
- The examples rely on associated calls such as `Z::A`, `Z::B`, `Z::C`, `Z::D`, `Z::E`, `Z::F`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::too_many_arguments, clippy::diverging_sub_expression)]`
- `#![warn(clippy::many_single_char_names)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/many_single_char_names.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 5 expected diagnostic marker(s), primarily for `many_single_char_names`.
- Local declaration count: 8 parsed declarations and 5 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
