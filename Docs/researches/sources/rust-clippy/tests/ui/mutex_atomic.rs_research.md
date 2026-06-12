# Research: sources/rust-clippy/tests/ui/mutex_atomic.rs
## Purpose
This listed Clippy UI source is a focused regression test for mutexes around types that could use atomics. It is 79 lines long and exercises `mutex_integer`, `mutex_atomic` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mutex_integer`, `mutex_atomic`.
- Top-level functions include `main`, `issue13378`, `wrongly_unmangled_macros`.
- Local macros include `test_expr`, usually to check macro hygiene and suggestion applicability.
- The examples rely on associated calls such as `AtomicBool::new`, `Mutex::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers const contexts, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mutex_integer)]`
- `#![warn(clippy::mutex_atomic)]`
- `#![allow(clippy::borrow_as_ptr)]`
Imports/extern crates used by the examples:
- `use std::sync::Mutex;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mutex_atomic.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 15 expected diagnostic marker(s), primarily for `mutex_integer`, `mutex_atomic`.
- Local declaration count: 4 parsed declarations and 15 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
