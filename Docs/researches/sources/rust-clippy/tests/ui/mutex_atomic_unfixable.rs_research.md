# Research: sources/rust-clippy/tests/ui/mutex_atomic_unfixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for unfixable mutex-to-atomic cases. It is 13 lines long and exercises `mutex_atomic`, `mutex_integer` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mutex_atomic`, `mutex_integer`.
- Top-level functions include `issue13378`.
- The examples rely on method calls such as `lock`, `unwrap` and associated calls such as `Mutex::new`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mutex_atomic, clippy::mutex_integer)]`
Harness directives declared in the file:
- `//@no-rustfix`
Imports/extern crates used by the examples:
- `use std::sync::Mutex;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mutex_atomic_unfixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Suggestion applicability is part of the test surface; some diagnostics are intentionally not rustfix-applied.
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@no-rustfix`
- Inline `//~` annotations assert 1 expected diagnostic marker(s), primarily for `mutex_atomic`, `mutex_integer`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 1 parsed declarations and 1 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
