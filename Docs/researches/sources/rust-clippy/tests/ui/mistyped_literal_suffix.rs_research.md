# Research: sources/rust-clippy/tests/ui/mistyped_literal_suffix.rs
## Purpose
This listed Clippy UI source is a focused regression test for literal suffixes that look mistyped. It is 71 lines long and exercises `mistyped_literal_suffixes` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mistyped_literal_suffixes`.
- Top-level functions include `main`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
Harness directives declared in the file:
- `//@aux-build: proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::with_span;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mistyped_literal_suffix.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build: proc_macros.rs`
- Inline `//~` annotations assert 16 expected diagnostic marker(s), primarily for `mistyped_literal_suffixes`.
- Local declaration count: 1 parsed declarations and 16 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
