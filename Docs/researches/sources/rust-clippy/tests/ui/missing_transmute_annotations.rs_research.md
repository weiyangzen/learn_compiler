# Research: sources/rust-clippy/tests/ui/missing_transmute_annotations.rs
## Purpose
This listed Clippy UI source is a focused regression test for `transmute` calls without explicit type annotations. It is 82 lines long and exercises `missing_transmute_annotations` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_transmute_annotations`.
- Top-level functions include `bar`, `foo1`, `foo2`, `main`.
- Enums: `Foo`.
- Local macros include `local_bad_transmute`, usually to check macro hygiene and suggestion applicability.
- The examples rely on associated calls such as `std::mem::transmute`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers unsafe blocks or unsafe functions, const contexts, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_transmute_annotations)]`
- `#![allow(clippy::let_with_type_underscore)]`
Harness directives declared in the file:
- `//@aux-build:macro_rules.rs`
Imports/extern crates used by the examples:
- `extern crate macro_rules;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_transmute_annotations.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:macro_rules.rs`
- Inline `//~` annotations assert 11 expected diagnostic marker(s), primarily for `missing_transmute_annotations`.
- Local declaration count: 6 parsed declarations and 11 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
