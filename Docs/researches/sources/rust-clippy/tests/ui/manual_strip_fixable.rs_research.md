# Research: sources/rust-clippy/tests/ui/manual_strip_fixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for rustfix-safe manual prefix/suffix stripping cases. It is 18 lines long and exercises `manual_strip` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_strip`.
- Top-level functions include `main`.
- The examples rely on method calls such as `ends_with`, `len`, `starts_with`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_strip)]`
- `#![allow(clippy::uninlined_format_args)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_strip_fixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 2 expected diagnostic marker(s), primarily for `manual_strip`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 1 parsed declarations and 2 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
