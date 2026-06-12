# Research: sources/rust-clippy/tests/ui/mem_forget.rs
## Purpose
This listed Clippy UI source is a focused regression test for calls to `mem::forget` and related ownership hazards. It is 30 lines long and exercises `mem_forget` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mem_forget`.
- Top-level functions include `main`.
- The examples rely on associated calls such as `Arc::new`, `Rc::new`, `String::new`, `memstuff::forget`, `std::mem::forget`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
Imports/extern crates used by the examples:
- `use std::rc::Rc;`
- `use std::sync::Arc;`
- `use std::mem as memstuff;`
- `use std::mem::forget as forgetSomething;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mem_forget.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `mem_forget`.
- Local declaration count: 1 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
