# Research: sources/rust-clippy/tests/ui/missing_const_for_thread_local.rs
## Purpose
This listed Clippy UI source is a focused regression test for thread-local initializers that can be const. It is 77 lines long and exercises `missing_const_for_thread_local` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_const_for_thread_local`.
- Top-level functions include `main`, `issue_12637`, `f`.
- The examples rely on method calls such as `get`, `set` and associated calls such as `RefCell::new`, `String::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_const_for_thread_local)]`
Imports/extern crates used by the examples:
- `use std::cell::{Cell, RefCell};`
- MSRV attributes present: `1.58`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_const_for_thread_local.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 6 expected diagnostic marker(s), primarily for `missing_const_for_thread_local`.
- Local declaration count: 3 parsed declarations and 6 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
