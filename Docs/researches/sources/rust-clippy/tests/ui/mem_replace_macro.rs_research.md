# Research: sources/rust-clippy/tests/ui/mem_replace_macro.rs
## Purpose
This listed Clippy UI source is a focused regression test for macro-origin `mem::replace` regression behavior. It is 13 lines long and exercises `mem_replace_with_default` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mem_replace_with_default`.
- Top-level functions include `main`.
- The examples rely on associated calls such as `Default::default`, `String::from`, `std::mem::replace`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mem_replace_with_default)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::{external, inline_macros};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mem_replace_macro.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 1 expected diagnostic marker(s), primarily for `mem_replace_with_default`.
- Local declaration count: 1 parsed declarations and 1 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
