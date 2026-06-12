# Research: sources/rust-clippy/tests/ui/missing_inline_proc_macro.rs
## Purpose
This listed Clippy UI source is a focused regression test for proc-macro crate behavior for missing inline. It is 24 lines long and exercises `missing_inline_in_public_items` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_inline_in_public_items`.
- Top-level functions include `_foo`, `function_like`, `attribute`, `derive`.
- The examples rely on associated calls such as `TokenStream::new`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_inline_in_public_items)]`
Harness directives declared in the file:
- `//@ check-pass`
Imports/extern crates used by the examples:
- `extern crate proc_macro;`
- `use proc_macro::TokenStream;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_inline_proc_macro.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@ check-pass`
- There are no inline diagnostic markers; the file is likely a check-pass or regression guard for absence of the lint.
- `check-pass` indicates successful compilation without diagnostics is the expected signal.
- Local declaration count: 4 parsed declarations and 0 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
