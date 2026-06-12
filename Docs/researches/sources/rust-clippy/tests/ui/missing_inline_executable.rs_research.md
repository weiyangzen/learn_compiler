# Research: sources/rust-clippy/tests/ui/missing_inline_executable.rs
## Purpose
This listed Clippy UI source is a focused regression test for executable crate exception behavior for missing inline. It is 6 lines long and exercises `missing_inline_in_public_items` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_inline_in_public_items`.
- Top-level functions include `foo`, `main`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_inline_in_public_items)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_inline_executable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 1 expected diagnostic marker(s), primarily for `missing_inline_in_public_items`.
- Local declaration count: 2 parsed declarations and 1 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
