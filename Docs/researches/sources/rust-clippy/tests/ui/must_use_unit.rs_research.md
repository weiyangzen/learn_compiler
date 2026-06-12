# Research: sources/rust-clippy/tests/ui/must_use_unit.rs
## Purpose
This listed Clippy UI source is a focused regression test for `#[must_use]` on unit-returning functions. It is 27 lines long and exercises `must_use_unit` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `must_use_unit`.
- Top-level functions include `must_use_default`, `must_use_unit`, `must_use_with_note`, `foo`, `main`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::must_use_unit)]`
- `#![allow(clippy::unused_unit)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::external;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/must_use_unit.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 3 expected diagnostic marker(s), primarily for `must_use_unit`.
- Local declaration count: 5 parsed declarations and 3 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
