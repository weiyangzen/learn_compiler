# Research: sources/rust-clippy/tests/ui/manual_take.rs
## Purpose
This listed Clippy UI source is a focused regression test for boolean `if` patterns equivalent to `mem::take`. It is 67 lines long and exercises `manual_take` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_take`.
- Top-level functions include `main`, `msrv_1_39`, `msrv_1_40`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_take)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.39.0`, `1.40.0`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_take.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 2 expected diagnostic marker(s), primarily for `manual_take`.
- Local declaration count: 3 parsed declarations and 2 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
