# Research: sources/rust-clippy/tests/ui/methods_fixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for rustfix-safe method lint suggestions. It is 25 lines long and exercises `filter_next` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `filter_next`.
- Top-level functions include `main`, `msrv_1_27`, `msrv_1_26`.
- The examples rely on method calls such as `filter`, `into_iter`, `iter`, `next`, `next_back`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::filter_next)]`
- `#![allow(clippy::useless_vec)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.26`, `1.27`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/methods_fixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 3 expected diagnostic marker(s), primarily for `filter_next`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 3 parsed declarations and 3 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
