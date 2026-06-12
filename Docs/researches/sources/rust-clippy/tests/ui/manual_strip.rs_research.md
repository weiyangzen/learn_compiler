# Research: sources/rust-clippy/tests/ui/manual_strip.rs
## Purpose
This listed Clippy UI source is a focused regression test for manual prefix/suffix slicing after `starts_with` or `ends_with` checks. It is 111 lines long and exercises `manual_strip` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_strip`.
- Top-level functions include `main`, `msrv_1_44`, `msrv_1_45`.
- The examples rely on method calls such as `ends_with`, `into`, `len`, `push`, `starts_with`, `to_string`, `to_uppercase` and associated calls such as `String::from`, `str::to_string`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_strip)]`
Harness directives declared in the file:
- `//@no-rustfix`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.44`, `1.45`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_strip.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Suggestion applicability is part of the test surface; some diagnostics are intentionally not rustfix-applied.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@no-rustfix`
- Inline `//~` annotations assert 10 expected diagnostic marker(s), primarily for `manual_strip`.
- Local declaration count: 3 parsed declarations and 10 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
